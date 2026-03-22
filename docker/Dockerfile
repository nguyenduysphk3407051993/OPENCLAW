FROM node:22-bookworm
LABEL maintainer="OpenClaw Community"
LABEL description="OpenClaw - Enhanced with LaTeX, Pandoc, Gemini CLI, Crawl4AI, AI Toolkit"
LABEL version="4.4-ai-autopkg"
# ============================================
# Environment
# ============================================
ENV NODE_ENV=production \
    PNPM_HOME="/pnpm" \
    PATH="/home/openclaw/.npm-global/bin:/pnpm:/usr/local/bin:$PATH" \
    TZ=Asia/Ho_Chi_Minh \
    NO_UPDATE_NOTIFIER=true \
    HOME=/home/openclaw \
    OPENCLAW_STATE_DIR=/home/openclaw/.openclaw \
    DEBIAN_FRONTEND=noninteractive \
    PYTHONUNBUFFERED=1 \
    PIP_CACHE_DIR=/opt/ai-persist/pip-cache \
    AI_PERSIST_DIR=/opt/ai-persist \
    AI_PKG_DIR=/opt/ai-persist/python-packages
# Thêm AI packages bin vào PATH
# PYTHONPATH sẽ được set dynamically trong entrypoint (vì python version có thể khác)
ENV PATH="${AI_PKG_DIR}/bin:${PATH}"
# ============================================
# 1. System Dependencies
# ============================================
RUN apt-get update && apt-get install -y --no-install-recommends \
    git curl ca-certificates gnupg build-essential \
    python3 python3-pip python3-venv python3-pygments \
    tzdata pandoc poppler-utils ghostscript \
    fonts-noto ffmpeg nano vim \
    gosu sudo tini \
    apt-utils apt-transport-https software-properties-common \
    postgresql-client \
    # OCR system deps (nhẹ, cài sẵn vào image)
    tesseract-ocr tesseract-ocr-vie tesseract-ocr-eng \
    libgl1-mesa-glx libglib2.0-0 \
    # Audio deps
    libsndfile1 \
    # Build deps cho Python packages
    cmake pkg-config \
    && ln -snf /usr/share/zoneinfo/$TZ /etc/localtime \
    && echo $TZ > /etc/timezone \
    # FIX: symlink gosu vào /usr/local/bin để luôn tìm thấy trong mọi PATH context
    && ln -sf /usr/sbin/gosu /usr/local/bin/gosu \
    && rm -rf /var/lib/apt/lists/*
# ============================================
# 2. TeXLive Full (~5GB)
# ============================================
RUN apt-get update && apt-get install -y --no-install-recommends \
    texlive-full \
    && rm -rf /var/lib/apt/lists/*
# ============================================
# 3. Global NPM Tools (Gemini CLI + OpenZCA)
# ============================================
RUN npm install -g @google/gemini-cli openzca \
    && ln -sf "$(npm prefix -g)/bin/gemini" /usr/bin/gemini \
    && npm cache clean --force
# ============================================
# 4. Python Tools: yt-dlp & Crawl4AI + Playwright
# ============================================
RUN pip3 install --no-cache-dir --break-system-packages \
    yt-dlp \
    git+https://github.com/unclecode/crawl4ai.git \
    && python3 -m playwright install-deps chromium \
    && python3 -m playwright install chromium \
    && rm -rf /tmp/playwright* /root/.cache/pip
# ============================================
# 4a. AI Packages List + Auto-Install Script
#     Gói KHÔNG bake vào image — cài lần đầu khi container start
#     Persist trên volume → docker compose down KHÔNG mất
# ============================================
RUN mkdir -p /opt/ai-persist
# Danh sách gói Python AI cần cài (baked vào image để entrypoint đọc)
RUN cat > /opt/ai-packages.txt << 'PKGLIST'
# === AI / LLM SDKs ===
openai
anthropic
google-generativeai
langchain
langchain-community
langchain-openai
langchain-anthropic
litellm
# === Embedding & Vector DB ===
sentence-transformers
fastembed
tiktoken
chromadb
pgvector
# === RAG & Document Processing ===
llama-index
unstructured
pypdf
pymupdf
python-docx
python-pptx
openpyxl
beautifulsoup4
lxml
markdownify
# === OCR (Python) ===
pytesseract
easyocr
Pillow
opencv-python-headless
# === Data Analysis ===
pandas
numpy
scipy
scikit-learn
matplotlib
seaborn
plotly
tabulate
psycopg2-binary
sqlalchemy
# === Image & Video Processing ===
moviepy
rembg
imageio[ffmpeg]
# === Audio / Speech ===
openai-whisper
pydub
gtts
edge-tts
PKGLIST
# Script auto-install: kiểm tra & cài gói thiếu, persist vào volume
RUN cat > /usr/local/bin/ai-pkg-setup << 'AISCRIPT'
#!/bin/bash
# ============================================================
# AI Package Auto-Install
# - Đọc danh sách từ /opt/ai-packages.txt
# - Cài vào /opt/ai-persist/python-packages (volume mount)
# - Cache pip tại /opt/ai-persist/pip-cache (volume mount)
# - Lần đầu: cài ~10-15 phút, lần sau: skip ngay (~2 giây)
# ============================================================
set -e
PERSIST_DIR="/opt/ai-persist"
MARKER="$PERSIST_DIR/.ai-packages-installed"
PKGLIST="/opt/ai-packages.txt"
PY_PKGS="$PERSIST_DIR/python-packages"
PIP_CACHE="$PERSIST_DIR/pip-cache"
# Đảm bảo thư mục tồn tại
mkdir -p "$PY_PKGS" "$PIP_CACHE"
# Nếu marker tồn tại VÀ packages dir không trống → skip
if [ -f "$MARKER" ] && [ -d "$PY_PKGS/lib" ]; then
    echo "[ai-pkg] ✅ AI packages đã có trên volume (skip cài đặt)"
    return 0 2>/dev/null || exit 0
fi
echo "[ai-pkg] 🚀 Bắt đầu cài AI packages..."
echo "[ai-pkg] 📦 Target: $PY_PKGS"
echo "[ai-pkg] 💾 Cache: $PIP_CACHE"
# Lọc bỏ comment và dòng trống
PACKAGES=$(grep -v '^\s*#' "$PKGLIST" | grep -v '^\s*$' | tr '\n' ' ')
echo "[ai-pkg] 📋 Packages: $PACKAGES"
# Cài bằng --prefix → tạo cả lib + bin vào $PY_PKGS
# --prefix hoạt động đúng với root, không cần --user
pip3 install --break-system-packages \
    --cache-dir "$PIP_CACHE" \
    --prefix "$PY_PKGS" \
    $PACKAGES \
    2>&1 | tail -5
# Chown toàn bộ cho user openclaw
chown -R 1000:1000 "$PERSIST_DIR" 2>/dev/null || true
# Ghi marker với timestamp
echo "installed=$(date -Iseconds)" > "$MARKER"
echo "packages=$(echo $PACKAGES | wc -w)" >> "$MARKER"
echo "[ai-pkg] ✅ Đã cài xong $(echo $PACKAGES | wc -w) packages!"
echo "[ai-pkg] 💡 Packages persist tại volume, không mất khi docker compose down"
AISCRIPT
RUN sed -i 's/\r$//' /usr/local/bin/ai-pkg-setup \
    && chmod +x /usr/local/bin/ai-pkg-setup
# ============================================
# 4b. Fix PATH trong login shell
# ============================================
RUN printf '%s\n' \
    '# OpenClaw — giữ PATH đúng trong mọi login shell context' \
    'export PATH="/opt/ai-persist/python-packages/bin:/home/openclaw/.npm-global/bin:/pnpm:/usr/local/bin:${PATH}"' \
    'export PNPM_HOME="/pnpm"' \
    'export NODE_ENV=production' \
    'export OPENCLAW_STATE_DIR=/home/openclaw/.openclaw' \
    'export HOME=/home/openclaw' \
    'export PIP_CACHE_DIR=/opt/ai-persist/pip-cache' \
    '# PYTHONPATH set dynamically — detect python version' \
    'PYVER=$(python3 -c "import sys; print(f\"{sys.version_info.major}.{sys.version_info.minor}\")" 2>/dev/null || echo "3.11")' \
    'export PYTHONPATH="/opt/ai-persist/python-packages/lib/python${PYVER}/site-packages:${PYTHONPATH:-}"' \
    > /etc/profile.d/openclaw-path.sh \
    && sed -i 's/\r$//' /etc/profile.d/openclaw-path.sh \
    && chmod +x /etc/profile.d/openclaw-path.sh
# Wrapper /usr/local/bin/openclaw → node /app/dist/index.js
RUN printf '#!/bin/sh\nexec node /app/dist/index.js "$@"\n' \
        > /usr/local/bin/openclaw \
    && chmod +x /usr/local/bin/openclaw
# ============================================
# 5. Bun & PNPM
# ============================================
RUN curl -fsSL https://bun.sh/install | bash \
    && mv /home/openclaw/.bun/bin/bun /usr/local/bin/bun \
    && rm -rf /home/openclaw/.bun
RUN corepack enable && corepack prepare pnpm@9 --activate
# ============================================
# 6. User Setup (UID 1000)
# ============================================
RUN userdel -r node 2>/dev/null || true \
    && groupdel node 2>/dev/null || true \
    && groupadd -g 1000 openclaw \
    && useradd -u 1000 -g openclaw -d /home/openclaw -m -s /bin/bash openclaw \
    && echo "openclaw ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/openclaw \
    && chmod 0440 /etc/sudoers.d/openclaw \
    && mkdir -p /home/openclaw/.npm-global \
    && chown -R openclaw:openclaw /home/openclaw/.npm-global \
    && echo "prefix=/home/openclaw/.npm-global" > /home/openclaw/.npmrc \
    && chown openclaw:openclaw /home/openclaw/.npmrc
# ============================================
# 7. Helper Scripts
# ============================================
RUN cat > /usr/local/bin/install-pkg << 'EOF'
#!/bin/bash
set -e
echo "📦 Đang cài đặt: $@"
sudo apt-get update -qq
sudo apt-get install -y --no-install-recommends "$@"
sudo rm -rf /var/lib/apt/lists/*
echo "✅ Đã cài xong: $@"
EOF
RUN cat > /usr/local/bin/install-pip << 'EOF'
#!/bin/bash
set -e
echo "🐍 Đang cài Python package: $@"
pip3 install --break-system-packages \
    --cache-dir /opt/ai-persist/pip-cache \
    --prefix /opt/ai-persist/python-packages \
    "$@"
echo "✅ Đã cài xong: $@ (persist trên volume)"
EOF
RUN cat > /usr/local/bin/install-npm << 'EOF'
#!/bin/bash
set -e
echo "📦 Đang cài NPM package: $@"
sudo npm install -g "$@"
echo "✅ Đã cài xong: $@"
EOF
RUN sed -i 's/\r$//' /usr/local/bin/install-pkg /usr/local/bin/install-pip /usr/local/bin/install-npm \
    && chmod +x /usr/local/bin/install-pkg \
             /usr/local/bin/install-pip \
             /usr/local/bin/install-npm
# ============================================
# 8. Clone & Build OpenClaw Core
# ============================================
WORKDIR /app
ARG CACHE_BUST=1
RUN git clone --depth 1 https://github.com/openclaw/openclaw.git . \
    && chown -R openclaw:openclaw /app \
    && mkdir -p /pnpm /home/openclaw/.cache \
    && chown -R openclaw:openclaw /pnpm /home/openclaw
USER openclaw
RUN pnpm install --frozen-lockfile --ignore-scripts || pnpm install --ignore-scripts
RUN pnpm build
RUN pnpm ui:build 2>&1 || echo "⚠️  ui:build không thành công"
# ============================================
# 9. Entrypoint Script
# ============================================
USER root
RUN cat > /usr/local/bin/entrypoint.sh << 'ENTRY'
#!/bin/bash
set -e
# FIX 1: Dùng đường dẫn tuyệt đối — tránh "gosu: command not found"
GOSU="/usr/local/bin/gosu"
OPENCLAW_BIN="node /app/dist/index.js"
CONFIG_FILE="/home/openclaw/.openclaw/openclaw.json"
MARKER_OPENZALO="/home/openclaw/.openclaw/.openzalo-installed"
# Setup PYTHONPATH dynamically (detect python version)
PYVER=$(python3 -c 'import sys; print(f"{sys.version_info.major}.{sys.version_info.minor}")')
AI_SITE="/opt/ai-persist/python-packages/lib/python${PYVER}/site-packages"
export PYTHONPATH="${AI_SITE}:${PYTHONPATH:-}"
echo "=========================================="
echo "[entrypoint] OpenClaw v4.4-ai-autopkg"
echo "[entrypoint] Args: $@"
echo "[entrypoint] Python: ${PYVER} | AI site: ${AI_SITE}"
echo "=========================================="
# ============================================================
# 0. AI PACKAGES AUTO-INSTALL (persist trên volume)
#    Lần đầu: cài ~10-15 phút
#    Lần sau: skip ngay (~2 giây)
# ============================================================
echo "[entrypoint] 🤖 Kiểm tra AI packages..."
/usr/local/bin/ai-pkg-setup || echo "[entrypoint] ⚠️  AI packages setup lỗi, tiếp tục..."
# Chown AI persist dir cho user openclaw
chown -R openclaw:openclaw /opt/ai-persist 2>/dev/null || true
# 1. Tạo thư mục làm việc
echo "[entrypoint] 📁 Khởi tạo thư mục..."
for dir in \
    /home/openclaw/.openclaw \
    /home/openclaw/.openclaw/skills \
    /home/openclaw/.openclaw/extensions \
    /home/openclaw/.openclaw/workspace \
    /home/openclaw/.openzca \
    /home/openclaw/.npm-global; do
    mkdir -p "$dir" 2>/dev/null || true
done
chown -R openclaw:openclaw /home/openclaw/.openclaw 2>/dev/null || true
chown -R openclaw:openclaw /home/openclaw/.openzca 2>/dev/null || true
chown -R openclaw:openclaw /home/openclaw/.npm-global 2>/dev/null || true
# 2. Config mặc định
if [ ! -f "$CONFIG_FILE" ]; then
    echo "[entrypoint] ⚡ Sinh openclaw.json mặc định..."
    cat > "$CONFIG_FILE" << 'EOF'
{
  "gateway": {
    "port": 18789,
    "mode": "local",
    "bind": "lan",
    "controlUi": {
      "enabled": true,
      "dangerouslyAllowHostHeaderOriginFallback": true,
      "allowInsecureAuth": true
    },
    "auth": { "mode": "token", "token": "c95e046c2e849446da864f322fb9ef97bd6202181769da96dc39332bcacbd216" },
    "trustedProxies": [ "0.0.0.0/0" ]
  }
}
EOF
    chown openclaw:openclaw "$CONFIG_FILE"
fi
# 3. Doctor --fix
echo "[entrypoint] 🩺 Chạy doctor --fix..."
$GOSU openclaw $OPENCLAW_BIN doctor --fix --non-interactive 2>&1 || true
# ============================================================
# FIX 2: Tránh double prefix "node /app/... node /app/... onboard"
#
# Nếu không có args → hiện help
# Nếu $1 là "node", "openclaw", hoặc path tuyệt đối
#   → user đã truyền command đầy đủ, exec trực tiếp
# Nếu $1 là subcommand như "onboard", "gateway", ...
#   → prepend $OPENCLAW_BIN
# ============================================================
if [ $# -eq 0 ]; then
    echo "[entrypoint] ⚠️  Không có command, hiển thị help..."
    FINAL_CMD="$OPENCLAW_BIN --help"
else
    case "$1" in
        node|openclaw|/usr/local/bin/openclaw|/usr/bin/node)
            FINAL_CMD="$@"
            ;;
        bash|sh|/bin/bash|/bin/sh)
            # Shell access — exec trực tiếp, không qua openclaw
            FINAL_CMD="$@"
            ;;
        *)
            FINAL_CMD="$OPENCLAW_BIN $@"
            ;;
    esac
fi
echo "=========================================="
echo "[entrypoint] 🚀 Exec: $FINAL_CMD"
echo "=========================================="
cd /home/openclaw/.openclaw/workspace
exec $GOSU openclaw $FINAL_CMD
ENTRY
RUN sed -i 's/\r$//' /usr/local/bin/entrypoint.sh \
    && chmod +x /usr/local/bin/entrypoint.sh
# ============================================
# 10. Healthcheck & Runtime
# ============================================
HEALTHCHECK --interval=30s --timeout=10s --start-period=120s --retries=3 \
    CMD curl -sf http://localhost:18789/health || exit 1
STOPSIGNAL SIGTERM
WORKDIR /home/openclaw/.openclaw/workspace
EXPOSE 18789
ENTRYPOINT ["tini", "--", "/usr/local/bin/entrypoint.sh"]
CMD ["gateway", "--bind", "lan"]

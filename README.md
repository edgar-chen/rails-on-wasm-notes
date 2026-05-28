# Ruby on Rails on WebAssembly — Build Notes
# Ruby on Rails 編譯為 WebAssembly 筆記

Running a full Ruby on Rails 7.2 application entirely in the browser via WebAssembly, with no server required after the initial load.

將完整的 Ruby on Rails 7.2 應用程式編譯為 WebAssembly，直接在瀏覽器中運行，初次載入後不需要任何伺服器。

**Source app / 範例應用程式原始碼:** [edgar-chen/hello-rails](https://github.com/edgar-chen/hello-rails)

---

## Stack / 技術棧

| Component | Version |
|-----------|---------|
| Ruby | 4.0 (wasm32-unknown-wasip1) |
| Rails | 7.2.3.1 |
| wasmify-rails | 0.4.1 (gem) + 0.2.3 (npm) |
| wasi-vfs | 0.6.3 |
| SQLite (in-browser) | 3.46.1 |
| Vite + vite-plugin-pwa | 4.5 + 0.20.5 |
| Package manager | Flox (Nix-based) |

---

## Overview / 流程概覽

```
Rails app source
      ↓  wasmify:build:core   (~30 min, one-time)
ruby-core.wasm  (Ruby runtime + all gems compiled to WASM)
      ↓  wasmify:pack:core
app-core.wasm   (gems + wasi-vfs filesystem)
      ↓  wasmify:pack
app.wasm        (+ app source: config/, app/, lib/, db/)   ~78 MB
      ↓  vite build
pwa/dist/       (browser-deployable PWA with Service Worker)
```

---

## Step 1 — Project Setup / 專案建立

```bash
# Create Rails app (no bundle exec, using flox-managed Ruby 4.0)
rails new hello-rails --skip-git
cd hello-rails

# Simple hello world controller
rails generate controller hello index
# Set root route in config/routes.rb:
#   root "hello#index"
```

**`app/views/hello/index.html.erb`:**
```erb
<h1>Hello, World!</h1>
```

---

## Step 2 — Flox Environment / Flox 環境設定

The project uses [Flox](https://flox.dev) for reproducible per-project dependencies.

此專案使用 Flox 管理每個專案獨立的依賴環境。

**`.flox/env/manifest.toml`** (key entries):
```toml
[install]
rails.pkg-path = "rubyPackages_4_0.rails"
ruby_4_0.pkg-path = "ruby_4_0"
pkg-config.pkg-path = "pkg-config"
gcc.pkg-path = "gcc"
gnumake.pkg-path = "gnumake"
zlib.pkg-path = "zlib"
libyaml.pkg-path = "libyaml"
openssl.pkg-path = "openssl"
unzip.pkg-path = "unzip"
nodejs.pkg-path = "nodejs"

[vars]
GEM_HOME = ".flox/cache/gems"
GEM_PATH = ".flox/cache/gems"
BUNDLE_PATH = "vendor/bundle"
CPATH = "/nix/store/.../zlib-1.3.2-dev/include"
PATH = ".flox/cache:.flox/cache/npm/bin:$PATH"
```

---

## Step 3 — Gemfile Setup / Gemfile 設定

```ruby
gem "rails", "~> 7.2.3", groups: [:default, :wasm]
gem "wasmify-rails", groups: [:development, :wasm]

# tzinfo-data must be in the :wasm group (BUNDLE_ONLY=wasm)
group :wasm do
  gem "tzinfo-data"
end
```

```bash
flox activate -- bundle install
flox activate -- bash -c "RAILS_ENV=wasm BUNDLE_ONLY=wasm bundle install"
```

---

## Step 4 — wasmify Configuration / wasmify 設定

Generate WASM configuration:
```bash
flox activate -- bash -c "RAILS_ENV=wasm BUNDLE_ONLY=wasm bundle exec rails wasmify:install"
```

**`config/wasmify.yml`:**
```yaml
output_dir: pwa/public
pack_directories:
  - app
  - lib
  - config
  - db
  - public
exclude_gems:
  - bigdecimal   # C extension, not WASM-compatible; stub provided
  - nio4r
  - io-console
  - psych
  - date
```

---

## Step 5 — Build Core WASM / 編譯核心 WASM

This step compiles Ruby + all gems to `wasm32-unknown-wasip1`. Takes ~30 minutes.

此步驟將 Ruby 和所有 gem 編譯為 wasm32-unknown-wasip1 格式，約需 30 分鐘。

```bash
flox activate -- bash -c "RAILS_ENV=wasm BUNDLE_ONLY=wasm bundle exec rails wasmify:build:core"
```

Prerequisites installed manually / 手動安裝的前置工具:
- **wasi-vfs v0.6.3** — filesystem virtualizer for WASM
  ```bash
  # Download binary to .flox/cache/wasi-vfs
  # Add to PATH via flox manifest
  ```
- **yarn** — for PWA build
  ```bash
  npm install -g yarn --prefix .flox/cache/npm
  ```

---

## Step 6 — Pack Application / 打包應用程式

Pack the app source files into the WASM binary (~2 minutes):

```bash
flox activate -- bash -c "RAILS_ENV=wasm BUNDLE_ONLY=wasm bundle exec rails wasmify:pack"
# Output: pwa/public/app.wasm (~78 MB)
```

---

## Step 7 — PWA Setup / PWA 設定

```bash
flox activate -- bash -c "RAILS_ENV=wasm BUNDLE_ONLY=wasm bundle exec rails wasmify:pwa"
```

Fix npm package (wasmify-rails gem template references a non-existent npm package):

修正 npm 套件名稱（gem 範本中的套件名稱錯誤）：

**`pwa/package.json`** — change:
```json
"wasmify-rails": "^0.4.1"   ← does not exist on npm
```
to:
```json
"wasmify-rails": "^0.2.3"   ← correct npm package name
```

Also fix the same import in **`pwa/rails.sw.js`**:
```js
} from "wasmify-rails";   // ← correct
```

```bash
flox activate -- bash -c "cd pwa && yarn install && yarn build"
# Copy app.wasm to dist/
cp pwa/public/app.wasm pwa/dist/app.wasm
```

---

## Patches Required / 必要的修補

These patches were needed to make Rails boot in the Ruby 4.0 WASM environment.
以下修補是讓 Rails 在 Ruby 4.0 WASM 環境中啟動的必要變更。

### 1. `config/boot.rb` — Skip Bundler in WASM

```ruby
ENV["BUNDLE_GEMFILE"] ||= File.expand_path("../Gemfile", __dir__)
require "bundler/setup" unless RUBY_PLATFORM =~ /wasm/
# Gem paths are set up by ruby_wasm via `-r/bundle/setup` at VM init
```

### 2. `config/application.rb` — Add wasmify shim

```ruby
require_relative "boot"
require "wasmify/rails/shim"   # ← add this line
require "rails"
```

### 3. `config/environments/production.rb` — Guard sprockets config

```ruby
config.assets.compile = false if config.respond_to?(:assets)
```

### 4. `config/environments/wasm.rb` — Guard optional railties

```ruby
config.active_job.queue_adapter = :inline if config.respond_to?(:active_job)
config.action_mailer.delivery_method = :null if config.respond_to?(:action_mailer)
```

### 5. `config/initializers/assets.rb` — Guard assets initializer

```ruby
Rails.application.config.assets.version = "1.0" if Rails.application.config.respond_to?(:assets)
```

### 6. wasmify-rails shim patches (vendor/bundle)

These patch the vendored `wasmify-rails-0.4.1` gem to fix Ruby 4.0 WASM incompatibilities:

這些修補解決了 Ruby 4.0 WASM 環境下的相容性問題：

**`lib/wasmify/rails/shim.rb`** — Fix rubygems load order:
```ruby
# Setup Bundler
require "/bundle/setup"
require "rubygems"    # ← must load full rubygems before bundler
                      #   (WASM Ruby 4.0 doesn't auto-require it)
require "bundler"

# ...after existing patches, add:
# Ensure ErrorHighlight::VERSION is defined
if defined?(ErrorHighlight) && !defined?(ErrorHighlight::VERSION)
  module ErrorHighlight
    VERSION = "0.7.1"
  end
end
```

**`lib/wasmify/rails/shims/bigdecimal.rb`** — BigDecimal stub:
```ruby
class BigDecimal < Numeric
  def initialize(val = "0", prec = 0)
    @val = Float(val.to_s.gsub(/[^0-9.\-+eE]/, "")) rescue 0.0
  end
  def to_f = @val
  def to_s(_ = "F") = @val.to_s
  def finite? = @val.finite? != nil && @val.finite? != 0
  # ... (full implementation in source)
end
```

**`lib/wasmify/rails/shims/bigdecimal/util.rb`** — BigDecimal::Util stub:
```ruby
require "bigdecimal"
class Integer; def to_d = BigDecimal(to_s); end
class Float;   def to_d = BigDecimal(to_s); end
class String;  def to_d = BigDecimal(self);  end
```

**`lib/wasmify/rails/shims/erb/escape.rb`** — ERB::Escape stub (C ext not available):
```ruby
require "cgi/escape"
class ERB
  module Escape
    def html_escape(s) = CGI.escapeHTML(s.to_s)
    module_function :html_escape
  end
end
```

---

## Running / 執行

```bash
# Start dev server
flox activate -- bash -c "cd pwa && node node_modules/.bin/vite preview --host 0.0.0.0 --port 4173"

# Expose via Cloudflare tunnel
cloudflared tunnel --url http://localhost:4173
```

**`pwa/vite.config.js`** — Required headers for SharedArrayBuffer:
```js
preview: {
  allowedHosts: true,
  headers: {
    "Cross-Origin-Opener-Policy": "same-origin",
    "Cross-Origin-Embedder-Policy": "require-corp",
  },
},
```

On first load, the browser downloads and initializes the 78 MB `app.wasm`. Subsequent requests are handled entirely offline by the Service Worker — no server needed.

首次載入時瀏覽器會下載並初始化 78 MB 的 `app.wasm`。之後的所有請求都由 Service Worker 在離線狀態下處理，不需要任何伺服器。

---

## Why These Patches / 為什麼需要這些修補

| Issue | Root Cause | Fix |
|-------|-----------|-----|
| `Gem::Deprecate` not defined | Ruby 4.0 WASM doesn't auto-require rubygems | `require "rubygems"` before bundler |
| `bundler/setup` calls `exit` | Bundler can't find gems in WASM VFS | Skip bundler/setup in WASM (`unless RUBY_PLATFORM =~ /wasm/`) |
| `bigdecimal` LoadError | C extension excluded from WASM build | Pure Ruby stub in shims/ |
| `ERB::Escape` NameError | C extension `.so` loads silently without defining module | Pure Ruby shim intercepting `require 'erb/escape'` |
| `config.assets` NoMethodError | Sprockets railtie not loaded | `respond_to?(:assets)` guards |
| `tzinfo-data` not found | Must be in `:wasm` group for `BUNDLE_ONLY=wasm` | `group :wasm { gem "tzinfo-data" }` |
| `ErrorHighlight::VERSION` NameError | C ext creates module but omits VERSION constant | Manually define VERSION in shim |

---

## OPFS Warning / OPFS 警告

```
Ignoring inability to install OPFS sqlite3_vfs: Missing required OPFS APIs.
```

This warning is expected. The app falls back to a non-OPFS SQLite mode which works fine for basic usage. OPFS (Origin Private File System) provides persistent storage but requires a secure context with specific COOP/COEP headers — not available in all tunnel environments.

此警告是預期行為。應用程式會回退到非 OPFS 的 SQLite 模式，對基本使用沒有影響。OPFS 提供持久化儲存，但需要特定的 COOP/COEP headers，在某些 tunnel 環境下不一定可用。

---

## References / 參考資料

- [hello-rails — source app for this guide](https://github.com/edgar-chen/hello-rails)
- [wasmify-rails gem](https://github.com/palkan/wasmify-rails)
- [Ruby on Rails on WebAssembly (writebook example)](https://writebook-on-wasm.fly.dev/5/ruby-on-rails-on-webassembly)
- [ruby.wasm](https://github.com/ruby/ruby.wasm)
- [wasi-vfs](https://github.com/kateinoigakukun/wasi-vfs)
- [SQLite Wasm](https://sqlite.org/wasm)

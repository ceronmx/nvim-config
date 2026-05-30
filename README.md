# 💤 Neovim Config

My personal [LazyVim](https://github.com/LazyVim/LazyVim) setup, optimized for **.NET** and **Lua**.

## ✨ Features
- **LSP & DAP:** Automatic management via [Mason](https://github.com/williamboman/mason.nvim).
- **.NET Support:** Specialized debugging and tools via `easy-dotnet.nvim`.
- **Search:** Fast fuzzy finding with `fzf-lua`.
- **UI:** Modern look with `noice.nvim`, `snacks.nvim`, and `catppuccin`.

## 🚀 Setup
To recreate this configuration on a new machine:

1. **Prerequisites:** Install [Neovim (0.10+)](https://github.com/neovim/neovim/releases), [Git](https://git-scm.com/), [Ripgrep](https://github.com/BurntSushi/ripgrep), and a [Nerd Font](https://www.nerdfonts.com/).
2. **Clone:** 
   ```bash
   git clone https://github.com/ceronmx/nvim-config.git ~/.config/nvim
   ```
3. **Install:** Open `nvim`. Plugins will download and install automatically.
4. **Extras:** Run `:Mason` inside Neovim to install specific language servers or debuggers.

---
*Based on the [LazyVim starter template](https://github.com/LazyVim/starter).*

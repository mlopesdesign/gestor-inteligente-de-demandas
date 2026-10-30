# Registro de ações — Gestor Inteligente de Demandas

## 2026-10-30 — v0.2.51 · janela 800×600 fixa, nunca fora da tela
- Pedido explícito do Marcio no chat ("PODE CORRIGIR") para aplicar a correção da janela em todos os programas Neutralino dele (libera a regra 9.1 do AGENTS.md para esta mudança).
- CERTO: neutralino.config.json 800×600 (mín. 800×600), center, maximize false, useSavedState false; app.js: boot em 800×600 centralizado, guarda de posição inválida também no foco (windowFocus) e ignorando a janela minimizada.
- Instalador: usa taskkill (sem Get-Process .Path) — não precisou mexer.
- Testes 8/8 suítes; build.mjs + build-setup.ps1 OK. Setup: installer\GestorInteligenteDeDemandas-Setup-0.2.51.exe (SHA-256 F2D16963...7D94).
- NÃO instalado: o Setup exige administrador (Program Files, RequestExecutionLevel admin) — não contornei. Teste da janela no Windows pendente após instalar.
- update.json não atualizado (bump pula por BOM) e release não publicada — publicação pendente de liberação do Marcio.
- Fora do escopo, só registrado: sync.js ainda manda User-Agent GestorDesktop/0.2.47 e app_versao 0.2.39.
- Backup: _backup_0.2.50_pre-janela\

## 2026-10-30 — v0.2.52 · janela normal 1280×960
- Pedido do Marcio: medida de 800x600 para 1280 aresta longa → 1280×960 (4:3), mínimo 800×600 mantido. 0.2.51 nunca foi instalada nem publicada; esta a substitui.
- CERTO: neutralino.config.json width 1280/height 960; app.js: setSize 1280×960 no boot, no falso-maximizado e na guarda de fora-da-tela; versão nos 5 lugares + HISTORICO-VERSOES. Backup em _backup_0.2.51_pre-1280\.
- Testes 8/8 suítes; build.mjs + build-setup.ps1 OK. Setup: installer\GestorInteligenteDeDemandas-Setup-0.2.52.exe (SHA-256 95D912524B4222E3868C58D251AB9100D845FAED25E6EFF901AB8733AE699A35).
- Janela testada com o exe do dist (APPDATA isolado em artifacts\qa-janela, sem tocar no banco do Marcio): abre 320,60 1280×960; minimizar→restaurar 1280×960; maximizar 1936×1048; min de max→volta maximizada; restaurar 1280×960.
- NÃO instalado (Setup exige administrador) e NÃO publicado (update.json ainda 0.2.50). Commit/tag locais.

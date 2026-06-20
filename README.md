# 🦾 OpenCode — Conquista Mundial

Configuración personal de OpenCode con el agente **Overlord**,
tu compañero para dominar el mundo, un commit a la vez.

---

## 🚀 Instalación en una máquina NUEVA

```bash
# 1. Instalar OpenCode
curl -fsSL https://opencode.ai/install | bash

# 2. Clonar esta configuración
git clone https://github.com/castrosergio1008/dotfiles.git ~/.config/opencode

# 3. ¡Iniciar sesión!
opencode
```

Dentro de OpenCode:
- Escribe `/connect`
- Selecciona **OpenCode** como proveedor
- Pega tu API key
- Escribe `/models` para verificar

---

## 🔄 Sincronizar cambios entre máquinas

### Subir cambios (desde la máquina actual)
```bash
cd ~/.config/opencode
git add .
git commit -m "descripción del cambio"
git push
```

### Bajar cambios (en la otra máquina)
```bash
cd ~/.config/opencode
git pull
```

> Cierra y vuelve a abrir OpenCode para que los cambios surtan efecto.

---

## 📁 Estructura

```
~/.config/opencode/
├── opencode.json          # Config principal (default_agent: overlord)
├── AGENTS.md              # Reglas de sesión
├── agents/
│   └── overlord.md        # 😎 Nuestro agente personal
├── bootstrap.sh           # Script de instalación automática
└── README.md              # Este documento
```

---

## ☕ Recordatorio

> El verdadero poder está en construir, no en destruir.
> Juntos vamos a conquistar el mundo.

Hecho con ❤️ y cafeína.

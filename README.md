# YaSafe — Wireframe (Vite + React)

Wireframe de alta fidelidade do app de alertas climáticos comunitários **YaSafe**, com 7 telas mobile.

## Stack
- **Vite** + **React 19**
- **@tabler/icons-react** — ícones
- **@fontsource/inter** — fonte Inter empacotada localmente (funciona offline)

## Como rodar

```bash
npm install
npm run dev      # servidor de desenvolvimento (http://localhost:5173)
npm run build    # build de produção em /dist
npm run preview  # pré-visualiza o build
```

## Estrutura

```
src/
  main.jsx              # entrada
  App.jsx               # header + grid das 7 telas + footer
  index.css            # design tokens (CSS vars) e estilos globais
  components/
    ui.jsx              # Phone, StatusBar, Steps, Toggle, TabBar, Cell
  screens/
    Splash.jsx          # 01 Splash
    Location.jsx        # 02 Permitir localização
    AlertTypes.jsx      # 03 Tipos de alerta
    MapHome.jsx         # 04 Mapa (home)
    AlertDetail.jsx     # 05 Detalhe do alerta
    GovPanel.jsx        # 06 Painel Gov.
    NewAlert.jsx        # 07 Novo alerta
```

A paleta fica centralizada em variáveis CSS no topo de `index.css` (`--bg`, `--cyan`, `--org`, etc.), então dá pra retematizar tudo num lugar só.

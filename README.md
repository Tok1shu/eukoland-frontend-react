License: This project is licensed under the PolyForm Noncommercial License 1.0.0.
You are free to study, modify, and use this code for personal, educational, or non-commercial purposes. Commercial use is strictly prohibited.

# Screenshots

## Home
<img alt="image" src="https://github.com/user-attachments/assets/ce85ef0a-fb1f-4558-82a2-89c4b8c3ab96" />


## User space
<img width="1504" height="946" alt="image" src="https://github.com/user-attachments/assets/47d4f9de-4ecd-4387-b2f4-1bfb4c8132d0" />
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/37210b70-151a-4ce2-b3a2-c9d21ddd2069" />

<img width="1504" height="946" alt="image" src="https://github.com/user-attachments/assets/c536fd39-33d6-4d90-ab6a-1beeeba048a0" />
<img width="1504" height="946" alt="image" src="https://github.com/user-attachments/assets/b34048ea-abd9-4b73-a7f6-b3bf9a91ac72" />




# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is currently not compatible with SWC. See [this issue](https://github.com/vitejs/vite-plugin-react/issues/428) for tracking the progress.

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

```js
export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```

You can also install [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```

<!-- eukoland-ecosystem:start -->
## Public EukoLand projects / Публичные проекты EukoLand

| Project / Проект | English | Русский |
| --- | --- | --- |
| [eukoland-velocity](https://github.com/Tok1shu/eukoland-velocity) | Velocity proxy plugin for EukoLand with RabbitMQ integration, login validation, skin updates, and session management. | Плагин прокси Velocity для EukoLand с RabbitMQ, проверкой входа, обновлением скинов и управлением сессиями. |
| [eukoland-auth-multi](https://github.com/Tok1shu/eukoland-auth-multi) | EukoLand client authentication mod for Minecraft on Fabric, Forge, and NeoForge. | Клиентский мод авторизации EukoLand для Minecraft на Fabric, Forge и NeoForge. |
| [eukoland-enchant-rework](https://github.com/Tok1shu/eukoland-enchant-rework) | Minecraft plugin that rebalances Smite and Bane of Arthropods through damage modifiers for affected mobs. | Плагин Minecraft, меняющий баланс «Небесной кары» и «Бича членистоногих» через модификаторы урона по мобам. |

[Browse public repositories / Найти публичные репозитории](https://github.com/search?q=user%3ATok1shu+topic%3Aeukoland+is%3Apublic&type=repositories)
<!-- eukoland-ecosystem:end -->

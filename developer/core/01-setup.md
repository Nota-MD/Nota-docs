# Preparing the Development Environment

## Dependencies

- Rust 1.85 or later
- Node.js 22
- npm
- On Linux, WebKitGTK 4.1, GTK development packages, and build tools are also required

## Getting the Code

```sh
git clone https://github.com/Nota-MD/Nota.git
git clone https://github.com/Nota-MD/Nota-plugins.git
cd Nota
npm install
```

The two repositories should be placed side by side in the same directory. Development builds automatically load official
extensions from `../Nota-plugins/plugins`; you can also use `NOTA_PLUGINS_DIR` to point to another plugin directory.

## Starting

```sh
npm run app
```

When debugging only the frontend, you can run:

```sh
npm run dev
```

## First Check

```sh
npm run typecheck
npm test
npm run build
cd src-tauri
cargo test --lib
```

If platform dependencies or WebKitGTK installation fails, please refer to the main repository
[`docs/06-build-run-test.md`](https://github.com/Nota-MD/Nota/blob/main/docs/06-build-run-test.md).

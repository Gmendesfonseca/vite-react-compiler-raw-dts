# `.d.ts?raw` fails with React Compiler in `@vitejs/plugin-react`

```sh
npm install
npm run build                    # fails: "default" is not exported by "src/types.d.ts?raw"
npm run build:without-compiler   # passes
```

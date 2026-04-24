1. echo "node_modules/"
2. npm install husky --save-dev
3. npx husky init
4. npm install --save-dev lint-staged eslint prettier eslint-config-prettier eslint-plugin-prettier
5. npm list

# git_test_01@ /Users/eunbi/git_test_01

# ├── eslint-config-prettier@10.1.2

# ├── eslint-plugin-prettier@5.2.6

# ├── eslint@9.25.1

# ├── husky@9.1.7

# ├── lint-staged@15.5.1

# └── prettier@3.5.3

6. npx eslint --init

# JavaScript

# To check syntax and find problems

# JavaScript modules (import/export)

# None of these

# no

# Browser

# Yes - npm

7. echo "npx lint-staged" > .husky/pre-commit
8. echo "npm run build && npm test" > .husky/pre-push // 빌드 후 테스트까지 정상으로 통과하면 push 하는 조건
9. package.json에 추가
   {
   "name": "husky-lintstaged-eslint-prettier-example",
   "version": "1.0.0",
   "scripts": {
   "lint": "eslint . --ext .js,.jsx", // 직접 실행 용
   "format": "prettier --write .", // 직접 실행 용
   "prepare": "husky install" // clone 후 .husky 자동 세팅
   },
   "devDependencies": {
   "eslint": "^8.58.0",
   "prettier": "^3.3.1",
   "husky": "^9.1.7",
   "lint-staged": "^15.2.2",
   "eslint-config-prettier": "^9.1.0",
   "eslint-plugin-prettier": "^5.1.3"
   },
   "lint-staged": { // staged 상태의 파일들만 빠르게 검사하는 용 - pre-commit에서 실행
   "**/\*.{js,jsx}": [
   "eslint --fix",
   "prettier --write"
   ],
   "**/\*.{html,css,json,md}": [
   "prettier --write"
   ]
   }
   }
10. es.config.mjs 추가
    import js from "@eslint/js";
    import globals from "globals";
    import prettierPlugin from "eslint-plugin-prettier";
    import prettierConfig from "eslint-config-prettier";
    import { defineConfig } from "eslint/config";

export default defineConfig([
{
files: ["**/*.{js,mjs,cjs}"],
plugins: { js, prettier: prettierPlugin },
languageOptions: {
globals: globals.browser,
ecmaVersion: "latest",
sourceType: "module",
},
extends: ["js/recommended"],
rules: {
...prettierConfig.rules,
"prettier/prettier": "error",
"no-unused-vars": "warn",
"no-console": "warn",
},
},
{
files: ["**/*.{html,css,json,md}"],
plugins: { prettier: prettierPlugin },
rules: {
"prettier/prettier": "error",
},
},
]); 10. .prettierrc (만들지 않아도 기본으로 설정된 값 있음)
{
"semi": true,
"singleQuote": true,
"tabWidth": 2,
"trailingComma": "all",
"printWidth": 100
}

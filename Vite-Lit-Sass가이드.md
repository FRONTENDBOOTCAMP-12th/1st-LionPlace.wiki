# Vite,Lit,Sass 가이드 페이지

## 소개

`Vite` 환경에서 `Lit,Sass`를 활용해 컴포넌트를 만들 때 저희가 썼던 구성 및 적용 방법입니다.

## 설치 및 설정

```
npm i -D vite-plugin-inline-css-modules
```

터미널 환경, 프로젝트 root 위치에서 해당 플러그인을 설치합니다.

### vite.config.js 파일

```js
import inlineCssModules from "vite-plugin-inline-css-modules";

export default defineConfig({
  // build 등 다른 config들이 존재(생략)
  plugins: [inlineCssModules()],
});
```

모듈을 `import`하고, 플러그인을 적용합니다.

### scss.d.ts 파일

![scss.d.ts파일 위치](https://github.com/user-attachments/assets/d0986010-86c5-4a0e-b690-ccf5ff7ab7b6)

`scss.d.ts` 파일을 해당 위치에 위치시킵니다.

```ts
declare module "*.scss?inline" {
  const content: string;
  export default content;
}
```

scss.d.ts파일을 작성합니다.

## 적용

```ts
import styles from "./login.scss?inline";

static styles?: CSSResultGroup | undefined = css`
    ${unsafeCSS(styles)}
  `;
```

원하는 컴포넌트 `ts` 파일에 `import`를 한 뒤, `LitElement` 내부에 `styles`를 적용하는 방식입니다.

적용해보니, 빌드 및 `preview`까지도 잘 동작했습니다.

읽어주셔서 감사합니다.

Welcome to the CODE wiki!


# Bouwen

Ik gebruik mijn _app.js bestand om mijn font te definiëren. ook koppel ik mijn global.css bestand hieraan zodat ik de css van mijn body en html elementen daar kan gebruiken:

```js
import { Inter } from "next/font/google";
import "../public/styles/global.css";

const inter = Inter({ subsets: ["latin"] });

export default function MyApp({ Component, pageProps }) {
  return (
    <>
      <style jsx global>{`
        html {
          font-family: ${inter.style.fontFamily};
        }
      `}</style>
      <Component {...pageProps} />
    </>
  );
}
```
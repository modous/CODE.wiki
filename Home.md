Welcome to the CODE wiki!


# Bouwen

Ik heb deze blog gebruikt voor het implementeren van de font in het Nextjs Framework:
https://shipsaas.com/blog/how-to-add-font-in-nextjs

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

```css
.header{
    margin-top: 0px;
    font-size: 36px;
}
```

Ik heb gebruik gemaakt van deze link voor de juiste font grootte van bijvoorbeeld mijn header: https://www.wix.com/studio/blog/font-size#:~:text=Headings%20%2D%20The%20headings%20should%20be,use%20around%2035px%20for%20headings.
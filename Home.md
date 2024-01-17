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

In nextjs wordt in plaats van class attribuut className gebruikt. Ook worden buttons en images geïmporteerd. Zo heet een img dus IMAGE en button krijgt een hoofdletter. Ik gebruik pages in plaats van de app.router omdat dit minder ingewikkeld is en ik het overzichtelijker vind.
Zo ziet mijn bestanden layout er nu uit:

<img width="256" alt="image" src="https://github.com/modous/CODE/assets/34092733/3caa1ae3-3d9a-4323-a664-7976765320bb">

Zoals je ziet werk ik met components en is er een layout pagina. In de layout pagina kan je zoals de naam het al zegt mijn layout van elke pagina vinden. Hier is mijn header en footer bijvoorbeeld te vinden. Ik heb ervoor gezorgd dat de content van elke pagina in de main komt met de layout eromheen door gebruik te maken van children. Zo ziet de layout er uit:

```html
export default function Layout({ children }) {
  return (
    <>
      <header className={styles.Header}>
        <Link href="/">
          <img
            className={styles.Logo}
            width="100"
            height="50"
            src="/CodeBlack.png"
            alt="Code logo"
          />
        </Link>

        <DropDownMenu />
      </header>
      <main>{children}</main>
      <footer>
        <a href="https://zakka.dev" target="__blank">
          My homepage
        </a>
      </footer>
    </>
  );
}
```

Zoals je ziet gebruik ik ook de Link element. Dit is normaal een a href maar in Nextjs wordt het op deze manier gebruikt. 

Zoals je ziet wrap ik mijn content van mijn index.js met de layout die ik heb aangemaakt. Alles wat in de layout zit dat kan je zien als children die je in de layout component ziet, dit zit allemaal dus nu in de "main":

<img width="440" alt="image" src="https://github.com/modous/CODE/assets/34092733/d88b7bd3-a4bb-4808-b9e3-d12e2a8312b8">


Ook Heeft Krijn mij gevraagd waarom ik een een button importeer uit Nextjs of een <IMAGE> gebruik in plaats van een normale img. Ik ben dit toen na gaan vragen aan programmeurs die tijdens de stagemarkt gekomen waren. Zei vertelden dat het bijna niet uit maakte op gebied van performance en dat dat de manier is in Nextjs. Ik heb gekozen om het op de manier van Krijn te doen omdat ik geen positief punt zag om het op de nextjs manier te doen:

```html
 <img
                className={styles.telIcoon}
                src="https://sleeknotecom.wpenginepowered.com/wp-content/uploads/2020/10/Phone-2.svg"
                alt="telefoon icoontje"
              />{" "}
              06 8212217
            </li>
```


Nu even naar de styling. In Nextjs gebruik je className={name} om een class naam aan te maken. De class moet wel geïmporteerd worden om hem als css element te gebruiken. Hieronder kan je zien hoe ik dat met mijn button component doe. Mijn style map heet ook iets anders dan wat je normaal zou noemen, namelijk: Button.module.css 

```html
import { pink, blue, black } from "./Button.module.css";

//export default function Button({children, onClick})
export default function Button(props) {
  return (
    <button className={black} onClick={props.onClick}>
      {props.children}
    </button>
  );
}

```

Als voorbeeld heb ik nu 3 classes geïmporteerd "Pink" "Blue" en "Black" voor deze ene button heb ik nu dus 3 verschillende classes waartussen ik snel kan verwisselen als ik wil. Ik gebruik nu alleen de "Black" class dus de andere classes zijn uitgeschakeld. 

Ook zie je dat ik met props werk. Props en children zijn in principe hetzelfde alleen anders verwoord. Je gebruikt de props element om verschillende buttons te maken met allemaal andere properties/classes. Ik verander nu elke keer de inhoud van de onClick door middel van: onClick={props.onClick}

```html
export default function Home() {
  return (
    <>
      <Layout>
        <p>wa</p>
        <Button onClick={() => alert("Dit is Alert nummer 1")}>klik</Button>
        <Button onClick={() => alert("Dit is een andere alert")}>
          niet klikken
        </Button>
      </Layout>
    </>
  );
}
```

Zoals je ziet kan ik door die prop nu 2 keer een onClick hebben op 2 verschillende buttons met allebij een andere resultaat wanneer er op geklikt wordt.  

# Testen

Ryan had een probleem met fast refresh van zijn website. Dus dat wanneer hij iets had aangepast aan zijn code dat hij de website handmatig moest refreshen i.p.v. dat dit automatisch gebeurd. Ik heb toen op internet 2 blogs kunnen vinden over hoe fast refresh werkt en wat mogelijke oplossingen konden zijn: https://blog.logrocket.com/7-common-next-js-hmr-issues/#:~:text=There%20are%20two%20actions%20that,set%20up%20in%20the%20file

https://medium.com/@devdo/how-to-enable-fast-refresh-in-next-js-6b6d55f9d13f

<img width="756" alt="image" src="https://github.com/modous/CODE/assets/34092733/6f739034-8229-4e48-ae11-5879a56c43eb">

<img width="560" alt="image" src="https://github.com/modous/CODE/assets/34092733/c68be7f5-e44f-4a04-bf7d-ee9e3115f6f1">

Voor Ryan was het voldoende om de .next file te verwijderen. 


### Bouw fase
## Sveltekit
**Start Sveltekit project** met `npm create`

`npm create svelte@latest my-app`

`cd my-app`

`npm install`

`npm run dev`

Je maakt pagina's door bestanden toe te voegen aan de src/routes-map van je project. 

## Hygraph

<img width="209" alt="Schermafbeelding 2024-01-27 om 13 53 49" src="https://github.com/EmonaSantiago/18.ILoveWebApp/assets/90447045/77f3cea3-22f7-4ecd-9867-8890a998daba">

**Guide**
* Schema;
Hierin maak ik de fields aan
* Content;
Hierin vul ik content in
* Playground;
Data op een rijtje gooien

In de terminal `npm i graphql-request`
( https://www.npmjs.com/package/graphql-request )

## .env
```
HYGRAPH_URL=""
HYGRAPH_KEY=""
PUBLIC_API_KEY=""

```


## Data inladen & Renderen
Data inladen `+page.server.js`

```
`import { gql } from 'graphql-request';
import { hygraph } from '$lib/utils/hygraph.js';

export async function load() {
	let query = gql`
		query Sessions {
                           sessions {
                           title
                           description {
                           text
                               }
                              }
                             }
	                   `;

	return await hygraph.request(query);
        }`
        ```

Het renderen van de data

<h2> Sessions.title <h/2>

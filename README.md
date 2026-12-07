# Employee CRUD — Angular

[English](#english) | [Italiano](#italiano)

## English

An Angular frontend for listing, adding, editing and deleting employee records. The interface uses reactive forms and an HTTP service to communicate with a separate API.

### Features and technology

- Employee list and forms for names and email addresses.
- Routing between list, add and edit views.
- Angular 14, TypeScript, RxJS, Bootstrap and Angular HttpClient.

### Backend and limitations

The existing service points to a local API and expects specific request parameters and response formats. The previous README referred to PHP and MySQL, but neither the backend nor its database schema is included here. A compatible API is required for the employee operations to work; update the API URL in `src/app/services/crud.service.ts` to match your environment.

The current deletion flow may not immediately refresh the list: the reload starts outside the delete response callback and the array operation does not update the stored list. Deletion is requested using GET in the existing client. The application and backend were not run as part of this documentation update.

### Local frontend

Install dependencies with `npm install` and start the frontend with `npm start`. Angular serves the application at [http://localhost:4200](http://localhost:4200) by default. A compatible Node.js version may be required for this older Angular release. These commands have not been verified during this update.

## Italiano

Un frontend Angular per visualizzare, aggiungere, modificare ed eliminare i dati dei dipendenti. L'interfaccia utilizza reactive forms e un servizio HTTP per comunicare con un'API separata.

### Funzionalità e tecnologie

- Elenco dipendenti e moduli per nome e indirizzo email.
- Navigazione tra le schermate di elenco, inserimento e modifica.
- Angular 14, TypeScript, RxJS, Bootstrap e Angular HttpClient.

### Backend e limitazioni

Il servizio esistente punta a un'API locale e richiede parametri e formati di risposta specifici. Il README precedente citava PHP e MySQL, ma il backend e lo schema del database non sono inclusi nel repository. Per le operazioni sui dipendenti serve un'API compatibile; aggiorna l'URL in `src/app/services/crud.service.ts` in base all'ambiente.

Il flusso di eliminazione potrebbe non aggiornare subito l'elenco: la ricarica parte fuori dal callback della risposta e l'operazione sull'array non modifica l'elenco salvato. Il client esistente richiede l'eliminazione tramite GET. L'applicazione e il backend non sono stati eseguiti durante questo aggiornamento della documentazione.

### Avvio del frontend

Installa le dipendenze con `npm install` e avvia il frontend con `npm start`. Per impostazione predefinita Angular serve l'applicazione su [http://localhost:4200](http://localhost:4200). Per questa versione precedente di Angular potrebbe essere necessaria una versione compatibile di Node.js. I comandi non sono stati verificati durante questo aggiornamento.

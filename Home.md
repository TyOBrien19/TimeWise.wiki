Welcome to the TimeWise wiki

# TimeWise
TimeWise is a productivity app meant to help students become more productive it includes to do lists, a calendar local weather and a section for notes. These notes can be quick things you might want to dot down or an essay it's up to you. The To-do list helps keep you organized and on top of your tasks. The app has a nice consistent feel hosting a dark blue and light pink through out the app.

## Pages
### Home Page / To-do List Page
  * The home page hosts the To-do list this is the first page you see when you open the app. 
  * It should allow you to add new tasks or clear tasks depending on your needs.
  * Each task can be checked of when completed.

### Calendar Page
  * The Calendar page consist of a weather card and a Ionic's date-time calendar.
  * Geo-location is used in the app to get your location.
  * Weather data is displayed from the "OpenWeather" API.
  * Your Geo-location is linked into the API so that the weather is relative to your current location.
  * Eyre Square Galway is the default location if Geo-location can't be accessed.

### Notes Page
  * The notes page allows users to add notes.
  * Can give your notes a title.
  * Can save, edit & delete notes.
  * Uses storage so that notes are saved and can be accessed even when the app has been closed.

## Code
### Home Page / To-do List Page
  * The To-do list page uses a few HTML and Ionic features such as 
  `<ion-header></ion-header>`
  `<ion-footer></ion-footer>`
  `<div></div>`
  `<br>`
  `<ion-list></ion-list>`
  `<ion-item></ion-item>`
  `<ion-checkbox></ion-checkbox>`
  `<ion-input></ion-input>`
  `<ion-button></ion-button>`

### Calendar Page
  * The Calendar page uses a few HTML and Ionic features such as 
  `<ion-header></ion-header>`
  `<ion-footer></ion-footer>`
  `<ion-card></ion-card>`
  `<ion-datetime></ion-datetime>`
  `<p></p>`
  `*ngif`
  `<ion-button></ion-button>`

### Notes Page
  * The Notes page uses a few HTML and Ionic features such as 
  `<ion-header></ion-header>`
  `<ion-footer></ion-footer>`
  `<ion-input></ion-input>`
  `<ion-card></ion-card>`
  `<textarea></textarea>`
  `*ngFor`
  `[(ngModel)]`
  `<ion-button></ion-button>`




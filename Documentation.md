# Components 
## Destination Selectors 
- **define cross-component styling? One person develops basic HTML/css template for this type of component?**
- Specified as `<dropdown>`s in instructions 

1. Park Selector 
   - Displays a list of options for a choice of National Park using NPS API
   - On selection, generates "parkSelected" Custom Event with identifying detail ___ and dispatches it 
     - detail must be able to be matched to some location-specific property in Weather Provider data set, such as coordinates; id of that object won't work, as this is a reference to an object's own array and doesn't correlate to anything outside of it

2. Attraction Selector
   - Displays a list of options for a choice of Attraction using Bizarrerie API
   - On selection, generates "attractionSelected" Custom Event with identifying detail ___ and dispatches it 

3. Eatery Selector
   - Displays a list of options for a choice of Eatery using Eateries API
   - On selection, generates "attractionSelected" Custom Event with identifying detail ___ and dispatches it

## Destination Previews
- **define cross-component styling? One person develops basic HTML/css template for this type of component?**
- Each Destination Preview section should display
  - The chosen destination name
  - A Details button that **on click?** displays more information about destination 

4. Park Preview
   - When a park is selected, displays name and details about the currently selected park
   - Listens for "parkSelected" Custom Event with identifying detail ___ 

5. Attraction Preview
   - When an attraction is selected, displays name and details about the currently selected attraction
   - Listens for "attractionSelected" Custom Event with identifying detail ___ 

6. Eatery Preview 
   - When an eatery is selected, displays name and details about the currently selected eatery 
   - Listens for "eateryChosen" Custom Event with identifying detail ___ 

## Other

8. Forecast
   - When a park is selected, displays a 5-day forecast for the currently selected park 
   - Listens for "parkChosen" custom event

7. Save Itinerary
   - Specified as <button> in instructions 
   - Only enabled when selections exist for all 3 Destinations 
   - On click, saves a new _itinerary object_ to JSON db with 3 properties - {parkName: //value// attractionName: //value// eateryName: //value//} 


9. Itinerary List 
   - Displays list of all previously saved itineraries 

---
 
# Directories and Files

- index.html

- scripts/
  - main/
  - attractions/
  - eateries/
  - parks/
  - weather/

- styles/
  - main.css

- personas/

- api/

---

# Themes/Styling
  - "Anna" persona
  - **Cross-component styling** : 
  - Font Family for Dropdowns and Buttons: @import url('https://fonts.googleapis.com/css2?family=Indie+Flower&display=swap'); font-family: Indie Flowers; 
  - Font Family for Title and Text: @import url('https://fonts.googleapis.com/css2?family=Julius+Sans+One&display=swap'); font-family:'Julius Sans One', sans-serif;
---

# Naming Conventions
- Casing
  - Directory names: camelCase/
  - Module file names: UpperCase.js
  - Non-module file names: camelCase.html
  - Classes:  ".camelCase"
    - child classes: ".camel__case" (example = .attractions__selector)
    - modifier (styled) classes: ".camel--case" (example = .container--navyBlue)
  - IDs: "#camelCase"

---
# Event handling
- Route all custom events through const `eventHub = document.querySelector(".container")`
- Custom Event Naming 





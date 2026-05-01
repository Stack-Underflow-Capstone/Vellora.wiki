Mileage Reimbursement Calculation

Owner: Ronald Perez

***


**Overview**


This part of the app figures out how much mileage money a trip should be worth using the per mile rates the user’s company or org set up in the backend, times how many miles the trip was. It also keeps parking, gas, and tolls separate and adds those up for the expense side. The main places this shows up are when you finish a GPS tracked trip and when you manually log a trip. We pull rate tables from the API, let the user pick a rate year or plan and then a category inside that plan, multiply cost per mile by miles, and send those numbers back when we save the trip.

**Requirements Covered**

In plain terms the feature should let users choose an approved reimbursement schedule and category, compute mileage dollars from miles times cost per mile, show the user the number before save, and send mileage total plus expense totals to the backend when the trip is submitted.

**Design / Architecture**

Rates are not hardcoded in the UI for the calculation path we use on tracking finished and manual log. Instead useRateOptions calls getRateCustomizations which hits /rate-customizations/ and then loads categories for each plan. Each category has a cost_per_mile number. The hook turns that into dropdown options so the label can show something like the category name and dollars per mile.
The mileage dollar amount is computed in a useEffect when the user has picked both a rate customization id and a category id and there is a distance string. The code finds the selected category object and does cost_per_mile * parseFloat(tripDistance) and stores that as tripValue with two decimal places. Distance comes from GPS routing on the finish screen via route params, or the user types distance on manual log.
Trip context TripDataContext carries notes, vehicle, rate ids, expenses, distance, and value between screens so we do not lose selections.
When the tracked trip is saved, endTrip gets a payload that includes miles, mileage_reimbursement_total, expense_reimbursement_total, rate_customization_id, rate_category_id, plus parking, gas, tolls, addresses, geometry, and status. Expenses can also be posted separately as line items through createTripExpense.

**APIs or Services Used**

rateCustomizations.ts for listing customizations and categories. Trips.ts for endTrip, createManualTrip, createTripExpense, etc. Mapbox geocoding is used on the finish trip screen to turn start and end coordinates into addresses; that is not the reimbursement math but it sits on the same screen.

**Endpoints Created or Consumed**

The frontend only consumes endpoints here. Examples we rely on for rates are GET style access to /rate-customizations/ and the category endpoints that hook uses. Trip completion uses the trips endpoints already defined in Trips.ts such as ending a trip with PATCH style data and posting expenses.

**Data Model Changes**

Nothing new on the device beyond React state. The backend owns rate customizations and categories. The important fields for math are cost_per_mile on each category and the trip fields miles, mileage_reimbursement_total, rate_customization_id, and rate_category_id when we persist.

**UI / UX**

Tracking finished shows the map, the trip details form, and editable value and distance fields in the footer so the user can adjust miles or dollars if something looks wrong before save. Manual log does the same kind of form with dates and typed distance. TripDetailsForm is the shared form for vehicle, rate plan, category, notes, and expense inputs. There is also a whole reimbursement section in the app for managing custom rate sets under app/reimbursement/ which feeds what shows up in the dropdowns through the API.

**Permissions & Privacy**

Choosing rates does not need extra phone permissions. GPS mileage comes from the tracking flow which does use location elsewhere in the app. Dollar amounts and mileage are sent to your backend when the user saves.

**Issues**

There are two different useEffect blocks in trackingFinished.tsx that both try to update tripValue from rate and distance. One path uses the category cost_per_mile which is correct for how the dropdowns work. The other tries to strip a dollar sign from rate and multiply, but rate is actually an id string from the dropdown, so that second effect can fight with the first or produce NaN style behavior. We should delete or fix the old effect so only the category based math runs.
Expense total adds gas, tolls, and parking with parseFloat; if those strings are empty it can turn into NaN until the user fills them, so defaulting to zero on parse is something we could tighten up.
Parsing floats from user input always risks rounding surprises for real money; the app rounds some places to two decimals but a full audit would match whatever accounting rules your sponsor wants.

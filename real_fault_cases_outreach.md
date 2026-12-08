# Finding real fault cases for the mileage-drop paper (v12 kit)

## What I searched (December 2026) and what I found
No public dataset with labeled real fuel-economy faults (fill-up histories + a verified repair date) turned up. Leads, none of which solves it directly:
- Ferndale fleet fuel economy (data.gov, CC0): real fleet fuel records, but no fault labels.
- Detroit fleet-maintenance data (authors' GitHub repo): real maintenance, but the data is under NDA and is not fuel-economy-labeled.
- EngineAD (Armanfard Lab, on request): real engine sensor faults, not fuel economy.
- LiU-ICE benchmark: faults are injected on a test bench, not field data.
So the paper must keep saying: "all faults are injected into real or simulated histories".

## What would count as a real case
One row per fill-up (or trip) for a car, plus the date or index when a verified fault began (workshop invoice: injector, O2 sensor, tyre pressure, brake drag, clogged air filter, etc.), plus healthy cars from the same source. Even 5-10 faulty and 10-20 healthy cars is useful as a case study (not as proof).

Columns (see real_cases_TEMPLATE.csv, created by Cell 9):
vehicle_id, fillup_index, distance_km, fuel_litres, expected_kml, fault_start_index, is_faulty
- expected_kml: the EPA combined km/L for that exact make/model/year (look it up on fueleconomy.gov; mpg x 0.425144).
- fault_start_index: the fill-up number at which the repair record says the problem began. Blank for healthy cars.

Rename the file to real_cases.csv, upload it next to the notebook and re-run Cell 9. Thresholds come from simulation only; nothing is tuned on your real cases.

## Who to ask (short email, edit freely)
Subject: Request: anonymised fuel-fill-up + repair records for a student research study

Hello <name>,
I am Aditya Kumar, a chemical-engineering student, working with Dr. Upadhyay on detecting gradual mileage drops from fill-up records. I am looking for a small anonymised set of vehicles with (1) fill-up records (date or order, km driven, litres) and (2) a workshop/repair record showing when a fuel-economy-related fault was found and fixed, plus some healthy vehicles for comparison. Make, model and year are needed; registration numbers, names and locations are not. Even 5-10 faulty vehicles would help. I would acknowledge your organisation (or keep it anonymous), share the results with you, and sign any data-use terms you need.
Thank you,
Aditya Kumar

Good places to ask: university or city vehicle fleets, taxi / delivery / school-bus operators in Zanzibar or Chennai, car-rental and workshop chains, fleet-telematics startups, and the authors of the datasets above.
Always get written permission for use in a paper, and remove identifying details.

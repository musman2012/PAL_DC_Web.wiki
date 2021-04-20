
A user interface (UI) component of the system must be delivered (preferably web based) which enables the users to interact with their data. 

## Users of the system - Access control
The UI component of the system will be used by line managers and technicians of sites (PAL’s customers) and PAL. Access control must be enforced so that:
* Only the concerned department is able to access the data (technicians should only be having access to engineering data)
* Site based access must be enforced with PAL being able to access customers’ engineering data as well

## Use-cases of data analysis (Mi Weigh Dashboard)
* Upon log-in to the system, only the details relevant to the user must be displayed
* The users should be able set a data-range which they want to further explore
* An aggregated data visualization (a pie-chart) displaying number of packs produced with respect to recipes
* An aggregated data visualization (a pie-chart) displaying number of packs produced with respect to lines
* A table showing number of packs produced in each production line
* A clickable list of batches in the timeframe selected on the start
* Upon selection of a specific batch from this list, the user should be able to drilldown to the detailed view of that batch
* The detailed view of batch should have graphs showing batch production speed (number of packs per minute), and average weight
* A graph showing speed of packs production w.r.t the line leaders
* There should be a button allowing the user to generate batch production report in a pre-defined format

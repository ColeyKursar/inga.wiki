# Using the Inga API
This documentation describes how to use R to connect to the Inga application and interact with it through the API.  

## Installing Requests
Firstly, it is easiest to use a R library called httr to interact with the API. It will make creating queries much simpler. The documentation for that library can be found [here](https://cran.r-project.org/web/packages/httr/httr.pdf).

## Background Information
The URL for the API is `http://coleykursarlab.chpc.utah.edu/api/`. Append the name of the table you would like to access (in all lowercase) to the url to access a specific table. (For example, to access the Chemistry table, the URL is `http://coleykursarlab.chpc.utah.edu/api/chemistry`.)

## Pagination
Because the data sets can get very large, they are 'paginated' into groups of 1000. The response object will contain a field `next` with the URL for the next page in the response. The data for that page will be contained within the `results` field of each page. 

## Querying the API
### Retrieving data from the API
In order to request information about a table or a row, use a `GET` request.

The basic R code to `GET` an entire table is below.

```r
url <- "http://coleykursarlab.chpc.utah.edu/api/chemistry/"    # The URL where the data are located
chemistry <- list()                                            # The array we will load the data into

while(TRUE) {                                                  # Keep looping until we run out of pages
    resp = GET(url)                                            # Request the data from the given url
    data = content(resp)                                       # Parse the result from JSON
    chemistry = c(chemistry, data$results)                     # Add the results to the chemistry array

    if(is.null(data$"next")) {                                 # If there is no next link ...
        break                                                  # ... then break out of the loop ...
    }                                                          
    else {                                                     # ... otherwise ...
        url = data["next"]                                     # ... set the URL to the next page and repeat.
    }                                   
```

If you are looking for specific values, you should create a list object with the name of the field you want to search on and the value you're looking for. An example is shown below.

```r
url <- "http://coleykursarlab.chpc.utah.edu/api/chemistry/"    # The URL where the data are located
chemistry <- list()                                            # The array we will load the data into

payload <- list('chemistry_number' = 'cLeg877')                    # Set up query params
resp = requests.get(url, query = payload)                     # Make the initial request

while(TRUE) {                                                  # Keep looping until we run out of pages
    resp = GET(url)                                            # Request the data from the given url
    data = content(resp)                                       # Parse the result from JSON
    chemistry = c(chemistry, data$results)                     # Add the results to the chemistry array

    if(is.null(data$"next")) {                                 # If there is no next link ...
        break                                                  # ... then break out of the loop ...
    }                                                          
    else {                                                     # ... otherwise ...
        url = data["next"]                                     # ... set the URL to the next page and repeat.
    }   
```

### Saving new data with the API
To write data to the database, you should use a `POST` request. This is different from a `GET` request, but the command to perform it is similar. One gotcha that may be strange at first is that if you want to associate a row with another row (like a key) you will have to `GET` the associated object and `POST` its id along with the new object. An example for this is shown below. 

```r

url = "http://coleykursarlab.chpc.utah.edu/api/plant"    # The URL where the data is located

payload = {'plant_number': '56',
           'site': 'Nourages'}                           # Set up query params for plant

resp = requests.get(url, params=payload)                 # Get the matching plant(s)
data = resp.json()                                       # Parse the resulting JSON

if len(data["results"]) != 1:                             # If more than one plant was returned...
    raise ValueError                                     # ...raise an error

plant_id = data["results"][0]["plant_id"]            # Otherwise, save the plant_id

url= "http://coleykursarlab.chpc.utah.edu/api/chemistry" # The URL for chemistry

new_chemistry = {
    "generic": false,
    "chemistry_number": "cFakeChem",
    "date": datetime.datetime.now(),
    "exp_min": "10",
    "exp_max": "",
    "fwg": "",
    "exp_vs_mat": "",
    "use_field": "",
    "box_number": "10",
    "extracted": False,
    "plant": plant_id
}                                                        # Set up new chemistry to save. Note, not all fields must be included. See table information for the required fields and the defaults for non-required fields

resp = requests.post(url, data=new_chemistry)            # Save the object

if resp.status_code >= 300:                              # A response code between 200 and 299 indicates success!
    raise ValueError
```
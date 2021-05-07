[This](https://www.digitalocean.com/community/tutorials/how-to-build-a-real-time-search-engine-with-node-vue-and-elasticsearch) tutorial was followed as the starting point to create a web application that can interact with Elasticsearch.

To create a web application (based on Vue and Node) that can add and delete data from Elasticsearch following steps on the very high level were followed:
* Install NPM
* Use NPM to create project package and install dependencies
* Install and start Elasticsearch
* Write data.js file that can create a new index in ES and add data to it
* Write index.js file which works as the brain of project (Routing webpages and interacting with ES)
* Create public and views directories from which 'views' hold HTML pages

## Setting Up Environment
`sudo apt-get update`

`sudo apt-get upgrade`

`sudo apt-get install npm`

Create a new directory, change to new directory.

`sudo npm init`

`npm install express body-parser elasticsearch`

### Downloading Elasticsearch:

`curl -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.12.1-amd64.deb`

`sudo dpkg -i elasticsearch-7.12.1.deb`

`sudo -i service elasticsearch start`

## Coding part

This is where Vue and Node knowledge would be needed. We wont be needing data ingestion part to be done by our code (data.js) in the code repository. But index.js and templates would need to be implemented. 
Vue.js is mostly being used to make our web pages more interactive, whereas Node being at the backend. 

```
<div class="panel-heading">
       <!-- display the city name and country  -->
       {{ result._source.name }}, {{ result._source.country }}
</div>
```

This further calls Javascript (Vue) code in the same file:

```
methods: {
        // make an axios request to the server with the current search query
        // here we are calling search function for our app listening at 3001, route for /search is defined in index.js
        search: function() {
            axios.get("http://18.135.118.116:3001/search?q=" + this.query)
                .then(response => {
                    this.results = response.data;

                })
        }
},
```

**Code from index.js**

```
app.get('/search', function (req, res){
  // declare the query object to search elastic search and return only 200 results from the first result found.
  // also match any data where the name is like the query string sent in
  let body = {
    size: 200,
    from: 0,
    query: {
      match: {
          name: req.query['q']
      }
    }
  }
  // perform the actual search passing in the index, the search query and the type
  client.search({index:'scotch.io-tutorial',  body:body, type:'cities_list'})
  .then(results => {
    res.send(results.hits.hits);
  })
  .catch(err=>{
    console.log(err)
    res.send([]);
  });

})
```

Most of the learning part [would be focusing on Vue](https://vuejs.org/v2/guide/) and Elasticsearch libraries ([express](https://expressjs.com/), [body-parser](https://www.npmjs.com/package/body-parser), (elasticsearch)[https://www.npmjs.com/package/@elastic/elasticsearch]).
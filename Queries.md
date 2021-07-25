Queries 

https://pod.inrupt.com/wepodrom/contacts/Person/eafe09c7-4741-4251-91e3-90b0ea2aa043/index.ttl#this

`SELECT * WHERE {
    ?s <http://www.w3.org/2006/vcard/ns#fn> ?o
}`

Returns 

?s https://pod.inrupt.com/wepodrom/contacts/Person/eafe09c7-4741-4251-91e3-90b0ea2aa043/index.ttl#this
?o Jerry
?s https://pod.inrupt.com/wepodrom/contacts/Person/898251c7-0d49-4dbf-8c5c-747941643699/index.ttl#this
?o cyrille


## Querying for WebID
Source : https://pod.inrupt.com/wepodrom/contacts/Person/eafe09c7-4741-4251-91e3-90b0ea2aa043/index.ttl#this
>Query

## SpaqlUpdate
https://comunica.dev/docs/query/getting_started/update_app/ 

`SELECT ?o WHERE {
    ?s <http://www.w3.org/2006/vcard/ns#value> ?o
}`

Result
?s https://pod.inrupt.com/wepodrom/contacts/Person/eafe09c7-4741-4251-91e3-90b0ea2aa043/index.ttl#16267672442057262483177223751
?o https://pod.inrupt.com/jerrykakooza/profile/card#me
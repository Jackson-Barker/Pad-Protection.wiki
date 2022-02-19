# UPDATE ASSET MUTATION
mutation updateAsset($name: String!, $estimatedValue: Int, $ppr: Int, $purchasedDate: Int, $location: String) {
  updateAsset(name: $name, estimatedValue: $estimatedValue, ppr: $ppr, purchasedDate: $purchasedDate, location: $location){
    name
    estimatedValue
    ppr
    purchasedDate
    location
  }
}
**QUERY VARIABLES:**
{
  "_id": "INSERT_AN_EXISTING_ID_HERE"
  "name": "CalvinsBigHouse",
  "estimatedValue": "198324",
  "ppr": "2300",
  "purchasedDate": "1560310894541"
  "location": "123 apple street, boulder, CO"
}
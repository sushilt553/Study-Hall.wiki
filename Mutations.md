## Mutations

```GQL
    mutation Signup($username: String!, $password: String!) {
        signup(username: $username, password: $password) {
            _id
            username
            token
            loggedIn
            masteryPoints
        }
    }

    mutation Login($username: String!, $password: String!){
        login(username: $username, password: $password){
            _id
            username
            token
            loggedIn
            masteryPoints
        }
    }

    mutation UpdatePoint($point: Int) {
        updatePoint(point: $point) {
            _id
            username
            masteryPoints
        }
    } 

    mutation ResetPoint($point: Int) {
        resetPoint(point: $point) {
            _id
            username
            masteryPoints
        }
    } 

```
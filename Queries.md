Queries

```GQL


    query Categories {
        categories {
            _id
            name
        }
    }



    query Category($categoryId: ID!) {
        category(_id: $categoryId) {
            _id
            name
            questions {
                _id
                title
                answer {
                    _id
                    title
                }
                options {
                    _id
                    title
                }
            }
        }
    }



    query AllQuestions {
        allQuestions {
            _id
            title
            category {
                _id
                name
            }
            answer {
                _id
                title
            }
            options {
                _id
                title
            }
        }
    }



    query CurrentUser {
        me {
            _id
            username
            masteryPoints
        }
    }



    query IsLoggedIn {
        isLoggedIn @client
    }


```
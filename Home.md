Welcome to the automation-test-best-practices wiki!



`
        RestAssured.given().
        when().
                get("/users/2/").
        then().
                statusCode(200);
`

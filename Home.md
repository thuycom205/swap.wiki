Welcome to the swap wiki!
` client = shopify.GraphQL()
            query = '''
               {
                  products(first:10, query:"tag:rental") {
                    edges {
                      node {
                        id
                        title
                      }
                    }
                  }
                }
              '''
            result = client.execute(query)
            d = json.loads(result)


`
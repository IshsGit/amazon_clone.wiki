# Sample State

```
{
  entities:{
    users:{
            1:{
                id: 1,
                email: 'ross@gmail.com',
                name: 'Rossman Louis'
              },
            2:{
                id: 2,
                email: 'daniel@mail.com',
                name: 'Kwar Danny'
              },
            3:{
                id: 3,
                email: 'justin@hotmail.com',
                name: 'Quarantine Justin'
              }
          },
    products:{
                1:{
                  id: 1,
                  name: 'Lemon',
                  description: 'Fresh',
                  category: 'grocery',
                  price: 1.99
                },
                2:{
                  id: 2,
                  name: 'AMD Radeon 4790',
                  description: 'fastest and loudest',
                  category: 'technology',
                  price: 1099.99
                },
                3:{
                  id: 3,
                  name: 'Coat',
                  description: 'Fine-Leather guaranteed',
                  category: 'apparel',
                  price: 1.99
                }
            },
    reviews:{
                1: {
                  id: 1,
                  user_id: 3,
                  product_id: 1,
                  body: 'It was orange',
                  rating: 3
                },
                2: {
                  id: 2,
                  user_id: 1,
                  product_id: 2,
                  body: 'Cant run minesweeper',
                  rating: 5
                },
                3: {
                  id: 3,
                  user_id: 2,
                  product_id: 3,
                  body: 'This is made out of eyelashes',
                  rating: 5
                }
            },
    cart:{
                1: {
                  id: 1,
                  user_id: 2,
                  product_id: 1,
                  quantity: 70
                },
                2: {
                  id: 2,
                  user_id: 3,
                  product_id: 1,
                  quantity: 100
                }
             }
  },
    ui: {
      loading: true/false,
      modal: true/false
    },
    errors: {
      login: ["Incorrect email or password"],
      reviewForm: ["review must be at least one character"],
    },
    session: { currentUserId: 2 }
}

```
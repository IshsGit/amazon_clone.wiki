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
                  userId: 3,
                  productId: 1,
                  body: 'It was orange',
                  rating: 3
                },
                2: {
                  id: 2,
                  userId: 1,
                  productId: 2,
                  body: 'Cant run minesweeper',
                  rating: 5
                },
                3: {
                  id: 3,
                  userId: 2,
                  productId: 3,
                  body: 'This is made out of eyelashes',
                  rating: 5
                }
            },
    cart:{
                1: {
                  id: 1,
                  userId: 2,
                  productId: 1,
                  quantity: 70
                },
                2: {
                  id: 2,
                  userId: 3,
                  productId: 1,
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
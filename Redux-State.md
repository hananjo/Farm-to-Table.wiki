# Example Redux State

```javascript
{
   users: {
      1: {
         id: 1,
         username: "Demo",
         email: "demo@aa.io"
      },
   },
   cart: {
       {
         userId: "1",
         productIds: [1, 2, 3, 4],
         quantity: [1, 1, 1, 2]
      },
   },
   products: {
      1: {
         id: 1,
         name: "Tomato",
         description: "roma tomato bright red",
         price: $1.50,
         rating: 5,
         ownerId: 1
      },
      2: {
         id: 2,
         name: "Grapes",
         description: "juicy grapes in season",
         price: $5,
         rating: 5,
         ownerId: 1
      },
      3: {
         id: 3,
         name: "Avocado",
         description: "Imported from Mexico",
         price: $3,
         rating: 5,
         ownerId: 1
      },
      4: {
         id: 4,
         name: "Carrots",
         description: "Orange carrots in a bag, comes in 2lbs",
         price: $5,
         rating: 4,
         ownerId: 1
      },
      5: {
         id: 5,
         name: "Apple",
         description: "Granny Smith Apples",
         price: $1,
         rating: 5,
         ownerId: 1
      },
      6: {
         id: 6,
         name: "Milk",
         description: "1 Gallon",
         price: $5,
         rating: 5,
         ownerId: 1
      },
   },
   session: {
      user: {
         id: 1,
         name: 'Demo',
      },
     cart: {
         userId: "1",
         productIds: [1, 2, 3, 4],
         quantity: [1, 1, 1, 2]}
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length"
      ]
}
```
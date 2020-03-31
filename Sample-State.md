```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "aemail@biz.com",
        firstName: "Andy",
        lastName: "Allen"
      },
      2: {
        id: 2,
        email: "bemail@biz.com",
        firstName: "Barry",
        lastName: "Banjo"
      },
      3: {
        id: 3,
        email: "cemail@biz.com",
        firstName: "Catherine",
        lastName: "Cullen"
      },
      4: {
        id: 4,
        email: "demail@biz.com",
        firstName: "Drake",
        lastName: "Davids"
      }
    },
    tasks: {
      1: {
        id: 1,
        category: "Office or Home Delivery",
        lengthOfTask: 3,
        date: 1588262400000,
        perHour: 25,
        userId: 1,
        maskerId: 1,
        description: "Please retrieve my prescription for HCTZ from Duane Reade at Union Square"
      },
      2: {
        id: 2,
        category: "Mount a TV or Mirror",
        lengthOfTask: 1,
        date: 1587407400000,
        perHour: 15,
        userId: 2,
        maskerId: 2,
        description: "Please help me hang my new flatscreen in my living room"
      }
    },
    masker: {
      1: {
        id: 1,
        userId: 3,
        location: "Manhattan",
        availableDays: [1,2,3,4,5],
        availableCategories: [
          "Assemble a Table or Desk", 
          "Mount a TV or Mirror", 
          "Move Boxes via Truck", 
          "Clean Bathroom or Kitchen", 
          "Fix a Running Toilet", 
          "Office or Home Delivery", 
          "Lift Furniture Upstairs", 
          "Plant Flowers"],
        biography: "Hi! My name is Catherine and I've been with MaskRabbit for years. Let me help you around the house. My rates are competitive and I have received all necessary training to make sure we practice proper social distancing."
      },
      2: {
        id: 2,
        userId: 4,
        location: "NYC",
        availableDays: [0,5,6],
        availableCategories: [
          "Assemble a Table or Desk", 
          "Mount a TV or Mirror", 
          "Move Boxes via Truck", 
          "Office / Home Delivery", 
          "Lift Furniture Upstairs", 
        biography: "My name is Drake. I'm strong, love helping others, and bring my own PPE to every job. You can count on me!"
      }
    }
  },
  ui: {
    loading: true/false
  },
  session: {
    currentUserId: 2
    }
  },
  errors: {
    login: ["Incorrect username and/or password"],
    location: ["Task location cannot be empty"],
    description: ["Task must have a description"],
    time: ["Please select a time"]
  }
}
```
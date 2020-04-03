```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "aemail@biz.com",
        firstName: "Andy",
        lastName: "Allen",
        taskIds: [1]
      },
      2: {
        id: 2,
        email: "bemail@biz.com",
        firstName: "Barry",
        lastName: "Banjo",
        taskIds: [2]
      },
      3: {
        id: 3,
        email: "cemail@biz.com",
        firstName: "Catherine",
        lastName: "Cullen",
        taskIds: []
      },
      4: {
        id: 4,
        email: "demail@biz.com",
        firstName: "Drake",
        lastName: "Davids",
        taskIds: []
      }
    },
    tasks: {
      1: {
        id: 1,
        categoryId: 1,
        lengthOfTask: 3,
        date: 1588262400000, //Date? Time? 
        perHour: 25,
        userId: 1,
        maskerId: 1,
        description: "Please retrieve my prescription for HCTZ from Duane Reade at Union Square"
        startAddress: "1 Union Square, NY, NY, 11111",
        endAddress: "321 Fake Street, NY, NY 11111",
        size: "", //??
        vehicleRequirements: "Subway"
      },
      2: {
        id: 2,
        categoryId: 2,
        lengthOfTask: 1,
        date: 1587407400000,
        perHour: 15,
        userId: 2,
        maskerId: 2,
        description: "Please help me hang my new flatscreen in my living room",
        startAddress: "123 Fake Street, NY, NY 11111",
        endAddress: "", //??
        size: "", //??
        vehicleRequirements: "Subway"
      }
    },
    masker: {
      1: {
        id: 1,
        userId: 3,
        location: "Manhattan",
        availableDayIds: [1,2,3],
        availableCategoryIds: [1,2],
        biography: "Hi! My name is Catherine and I've been with MaskRabbit for years. Let me help you around the house. My rates are competitive and I have received all necessary training to make sure we practice proper social distancing."
      },
      2: {
        id: 2,
        userId: 4,
        location: "NYC",
        availableDayIds: [4,5],
        availableCategoryIds: [2,3,4], 
        biography: "My name is Drake. I'm strong, love helping others, and bring my own PPE to every job. You can count on me!"
      }
    },
    categories: {
      1: {
        id: 1,
        name: "Office or Home Delivery",
        description: "Have a Masker bring to you some much needed supplies, whether that's lunch, your prescriptions, laundry, or anything else you might need but can't leave your house for."
      },
      2: {
        id: 2,
        name: "Mount a TV or Mirror",
        description: "Whether it's spending time with the family, adding a new screen for your office, or simply relaxing with your favorite streaming service, you want a qualified Masker hanging your television to make sure it stays up safe and level.",
      },
      3: {
        id: 3,
        name: "Clean Bathroom or Kitchen",
        description: "You want to make sure your home is clean and germ free, so have a qualified Masker come make your home feel like home. They provide their own PPE and will do a thorough job cleaning your specified room",
      },
      4: {
        id: 4,
        name: "Plant Flowers",
        description: "Social distancing doesn't mean you can't go outside. If you'd like some help with your garden, let one of our Masker's do the difficult parts so you can enjoy your lawn to the fullest extent."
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
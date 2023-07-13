```js
store = {

  session: {
    user: { ...userData }
  },

  instruments: {
    allUserInstruments: {
      [instrumentId]: { ...instrumentData }
    },
    singleUserInstrument: {
       ...instrumentData,
       practiceSessions: {
         [practiceSessionId]: {
         
         }
       }
       
    },
  },

  goals: {
    allUserGoals: {

    },
    singleUserGoal: {

    }
  },

  practiceSessions: {
    allPracticeSessions: {

    },
    singleUserPracticeSession: {

    }
  },
  
  repertoire: {
    allSongs: {

    }
  },

  achievements: {
    allUserAchievements: {
       
    }
  }

}
```
```{
  entities: {
    users: {
      1: {
        id: 1,
        email: "toddgurley@rams.com"
        ownedTeamIds: [11,53]
        leagueIds: [13,22]
      },
      2: {
        id: 2,
        email: "saquonbarkley@giants.com",
        ownedTeamIds: [2,33],
        leagueIds: [13,52],
      },
      3: {
        id: 3,
        email: "alvinkamara@saints.com",
        ownedTeamIds: [41,63],
        leagueIds: [11,22],
      },
    },
    leagues: {
      1: {
        id: 1,
        name: "No Punt Intended",
        teamIds: [41, 63, 2, 33, 11, 53],        
      },
      2: {
        id: 2,
        name: "The League",
        teamIds: [13, 24, 19, 34, 70, 1, 3 , 2, 9]   
      }
    },
    users_teams: {
      10: {
        id: 10,
        teamId: 13,
        playersIds: [11, 33, 51, 61, 92, 106, 143, 133, 22, 51, 77],
        leagueId: 13,
        userId: 3
      },
      15: {
        id: 15,
        teamId: 3,
        leagueId: 22,
        userId: 2
      },
      17: {
        id: 17,
        teamId: 5,
        leagueId: 52,
        userId: 1
      },
    },
    teams: {
      1: {
        id: 1,
        name: "He is forsaquon",
        playersIds: [1, 3, 5, 6, 9, 10, 14, 13, 24, 55, 77],
        leagueId: 52,
        userId:3
      }
      2: {
        id: 1,
        name: "Kamara Me?",
        playersIds: [2, 13, 43, 6, 3, 10, 22, 33, 27, 54, 37],
        leagueId: 13,
        userId: 1
      },
    },
    players: {
      1: {
        id: 1,
        first_name: "Saquon",
        last_name: "Barkley",
        age: 22,
        height: 132,
        weight: 225,
        photo_url: "www.picturehere.com/sbarkley",
        position: "Running Back",
        team: "New York Giants",
        experience: 1
      },
      2: {
        id: 2,
        first_name: "Todd",
        last_name: "Gurley",
        age: 24,
        height: 142,
        weight: 235,
        photo_url: "www.picturehere.com/tgurley",
        position: "Running Back",
        team: "Los Angeles Rams",
        experience: 3
      },
    },
    stats:{
      1: {
        id: 1,
        rushing_attempts: 230,
        rushing_yards: 1231,
        rushing_average: 5.1,
        rushing_touchdowns: 11,
        targets: 100,
        receiving_yards: 700,
        receiving_average: 15.3,
        receiving_long: 71,
        receiving_touchdowns: 5,
        player_id: 1
      }
      2: {
        id: 2,
        rushing_attempts: 230,
        rushing_yards: 1131,
        rushing_average: 4.7,
        rushing_touchdowns: 14,
        targets: 113,
        receiving_yards: 780,
        receiving_average: 17.3,
        receiving_long: 61,
        receiving_touchdowns: 7,
        player_id: 2
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}```
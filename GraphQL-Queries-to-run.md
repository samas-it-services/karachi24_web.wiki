Follow below tutorial and create the client

> [Build a React App Using AWS Amplify in Simple Steps (Part 2)](https://medium.com/better-programming/build-a-react-app-using-aws-amplify-in-simple-steps-part-2-59812ea29192)

# Get tweets by Day 

```graphql
query listK24Tweets {
    tweetByDay(tweet_date: "2020-11-21") {
    items {
      id
      text
      category
      topic
    }
  }
}
```

# Get tweets by Topic

```graphql
query listK24Tweets {

  tweetByTopic(topic: "karachi", sortDirection: DESC) {
    items {
      id
      text
      topic
      tweet_date
      tweet_created_at
    }
  }
}
```
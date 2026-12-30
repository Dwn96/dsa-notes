
## Problem

Implement a simplified Twitter supporting:

- Posting tweets.
    
- Following and unfollowing users.
    
- Retrieving the 10 most recent tweets from followed users and the current user.
    
- Returning tweets in newest-to-oldest order.
    

## Approach: Hash Maps + Sets + Max Heap (K-way Merge)

The key insight is to treat each user's tweet history as an already sorted list and merge these lists using a Max Heap.

Instead of collecting and sorting every tweet, we only keep the newest unprocessed tweet from each user in the heap.

## Data Structures

|Structure|Purpose|
|---|---|
|`Map` (`tweets`)|Maps user IDs to their tweet arrays|
|`Array`|Stores tweets chronologically|
|`Map` (`following`)|Maps each follower to a Set of users they follow|
|`Set`|Prevents duplicate following relationships|
|`MaxPriorityQueue`|Retrieves the newest tweet across multiple users|
|`time`|Global timestamp counter|

### Tweet representation

Each tweet is stored as an object:

```
{
    tweetId: 101,
    time: 1
}
```

The global timestamp guarantees that newer tweets have larger timestamps.

## Algorithm

### 1. postTweet(userId, tweetId)

1. Check whether the user already has a tweet array.
    
2. If not, initialize one.
    
3. Append the tweet with the current timestamp.
    
4. Increment the global timestamp.
    

**Why an Array instead of a Set?**

We need index-based access to traverse each user's tweets backwards during the k-way merge.

### 2. follow(followerId, followeeId)

1. Initialize a Set for the follower if one doesn't exist.
    
2. Add the followee to that Set.
    

### 3. unfollow(followerId, followeeId)

1. Prevent users from unfollowing themselves.
    
2. Remove the followee from the follower's Set.
    

### 4. getNewsFeed(userId)

1. Get the users that `userId` follows.
    
2. Create a copy of that Set and add `userId` to include their own tweets.
    
3. For every user, retrieve their latest tweet.
    
4. Insert each latest tweet into a Max Heap.
    
5. Extract the newest tweet globally.
    
6. Add its ID to the result.
    
7. Insert the next-oldest tweet from the same user's timeline using `index - 1`.
    
8. Repeat until we have 10 tweets or the heap is empty.
    

### Heap Entry

Each entry contains:

```
{
    tweet: tweets[index],
    userId: id,
    index
}
```

- `tweet`: The actual tweet and its timestamp.
    
- `userId`: Identifies whose timeline we're traversing.
    
- `index`: Tracks our current position in that user's tweet array.
    

**Priority callback:**

```
item => item.tweet.time
```

The timestamp is nested inside `tweet`, not directly on the heap entry.

### Why create a new Set?

```
const followees = this.following.get(userId) || new Set()

const users = new Set(followees)
users.add(userId)
```

We need to include the current user in their own feed without modifying their persistent following relationships.

`users` is a temporary collection used for retrieving tweets.

## Complete JavaScript Solution

```js
class Twitter {
    constructor() {
        this.tweets = new Map()
        this.following = new Map()
        this.time = 0
    }

    postTweet(userId, tweetId) {
        if (!this.tweets.has(userId)) {
            this.tweets.set(userId, [])
        }

        this.tweets.get(userId).push({
            tweetId,
            time: this.time++
        })
    }

    getNewsFeed(userId) {
        const pq = new MaxPriorityQueue(
            item => item.tweet.time
        )

        const followees = this.following.get(userId) || new Set()

        const users = new Set(followees)
        users.add(userId)

        // Insert the latest tweet from each user.
        for (const id of users) {
            const tweets = this.tweets.get(id) || []

            if (tweets.length > 0) {
                const index = tweets.length - 1

                pq.enqueue({
                    tweet: tweets[index],
                    userId: id,
                    index
                })
            }
        }

        const feed = []

        // Extract the 10 newest tweets.
        while (!pq.isEmpty() && feed.length < 10) {
            const { tweet, userId, index } = pq.dequeue().element

            feed.push(tweet.tweetId)

            // Expose the next-oldest tweet from this user.
            if (index > 0) {
                const tweets = this.tweets.get(userId)

                pq.enqueue({
                    tweet: tweets[index - 1],
                    userId,
                    index: index - 1
                })
            }
        }

        return feed
    }

    follow(followerId, followeeId) {
        if (!this.following.has(followerId)) {
            this.following.set(followerId, new Set())
        }

        this.following.get(followerId).add(followeeId)
    }

    unfollow(followerId, followeeId) {
        if (followerId === followeeId) return

        this.following.get(followerId)?.delete(followeeId)
    }
}
```

## Complexity Analysis

Let:

- $F$ = number of followed users plus the current user.
    
- $K$ = maximum feed size (10).
    
- $T$ = total tweets across those users.
    

|Operation|Time Complexity|
|---|---|
|`postTweet`|$O(1)$ amortized|
|`follow`|$O(1)$ average|
|`unfollow`|$O(1)$ average|
|`getNewsFeed`|$O(F + K\log F)$|

**Space complexity of** `**getNewsFeed**`**:** $O(F)$ for the heap and temporary user Set.

## Key Insights

1. **K-way merge:** Multiple individually sorted lists can be merged efficiently using a heap.
    
2. **One tweet per user:** Only the newest unprocessed tweet from each user needs to be in the heap.
    
3. **Index as a pointer:** After extracting a tweet, `index - 1` gives us that user's next-oldest tweet.
    
4. **Max Heap:** The highest timestamp is always extracted first.
    
5. **Global timestamps:** Allow us to compare tweets from different users without relying on actual dates.
    
6. **Array vs Set:** Arrays support indexed chronological traversal while Sets enforce uniqueness in following relationships.
    
7. **Self-inclusion:** Users must see their own tweets even if they don't explicitly follow themselves.
    

## Edge Cases

- User has no tweets.
    
- User follows nobody.
    
- User follows themselves.
    
- User tries to unfollow themselves.
    
- User unfollows someone they weren't following.
    
- User has fewer than 10 available tweets.
    
- Multiple users have tweets that need to be merged.
    
- User follows someone after that person has already posted tweets.
    
- User unfollows someone and their tweets should no longer appear in the feed.
    

## Pattern Recognition

This problem uses the **K-way Merge using a Heap** pattern.

Similar problems:

- Merge K Sorted Lists.
    
- Find K Pairs with Smallest Sums.
    
- Smallest Range Covering Elements from K Lists.
    

The general technique is to maintain one current candidate from each sorted list in a priority queue and expose the next candidate whenever one is extracted.
# COMP1230 Assignment 2: Voting Application — Create and Participate in Voting

**Course:** COMP 1230  
**Assignment Weight:** 7% of the final mark  
**Estimated Time:** 20 hours  
**Due Date:** October 28, 2025 @11:59

---

## 🎯 Objective
Build a PHP-based voting application that allows users to:
- Register and log in
- Create topics
- Vote on topics

The app will use **file handling, sessions, and cookies** for data storage and retrieval. You’ll implement each feature as a function, resulting in a complete voting system.

---

## 🛠 Features

The assignment is divided into multiple stages. Implement them in order.

---

## Part 1: User Registration and Login (15 points)

### Requirements
- **Register**
    - Store user data in `users.txt`
    - Format: `username:password` (one per line)
    - Redirect to login page after registration

- **Login**
    - Authenticate against `users.txt`
    - Start a session if credentials match
    - Redirect to Dashboard

- **Logout**
    - Destroy session and redirect to login

**Hints:**
- Ensure unique usernames
- Show error messages for failed logins

---

## Part 2: Topic Creation (20 points)

### Requirements
- Logged-in users can create topics with:
    - **Title**
    - **Description**

- Store topics in `topics.txt` with format:  
  `topicID|creator|title|description`

- Use `createTopic($creator, $title, $description)`
- Redirect to Topic List page after creation

**Hints:**
- Use unique IDs (incrementing)
- Use file functions for storage

---

## Part 3: Voting on Topics (30 points)

### Requirements
- Users can vote **up** or **down** once per topic
- Store votes in `votes.txt` with format:  
  `username|topicID|voteType`

- Functions:
    - `vote($username, $topicID, $voteType)`
    - `hasVoted($username, $topicID)`

- Display vote counts per topic
- (Optional) Leaderboard of top-voted topics

**Hints:**
- Use `getVoteResults($topicID)`
- Consider `flock()` for file locking

---

## Part 4: Viewing and Managing Voting History (20 points)

### Requirements
- Profile Page should show:
    - Topics user has voted on + vote type
    - Summary:
        - Total topics created
        - Total votes cast

- Functions:
    - `getUserVotingHistory($username)`
    - `getTotalTopicsCreated($username)`
    - `getTotalVotesCast($username)`

---

## Part 5: Cookies for User Preferences (15 points)

### Requirements
- Theme selector: **Light/Dark**
- Store theme in cookie
- Apply theme automatically on return

- Functions:
    - `setTheme($theme)`
    - `getTheme()`

---

## 📂 Required Functions

### User Management
- `registerUser($username, $password)`
- `authenticateUser($username, $password)`

### Topic Management
- `createTopic($username, $title, $description)`
- `getTopics()`

### Voting
- `vote($username, $topicID, $voteType)`
- `hasVoted($username, $topicID)`
- `getVoteResults($topicID)`

### Session & Cookies
- `setSession($key, $value)`
- `getSession($key)`
- `setCookie($key, $value)`
- `getCookie($key)`

### Built-in
- `show_source(__FILE__)` at the end

---

## 📝 Reflection
- Explain your approach, challenges, and solutions
- Add to **AI Usage Declaration (aud.pdf)**
- Must be in your own words

---

## 💡 Hints & Tips
- Use functions for each feature
- Test functions separately before integration
- Use PHP file functions (`fopen`, `fwrite`, etc.)
- Comment your code

---

## 📊 Grading Breakdown

| Component                        | Percent |
|----------------------------------|---------|
| User Registration/Login/Logout   | 15%     |
| Topic Creation                   | 20%     |
| Voting Mechanism & Display       | 30%     |
| Voting History & Summary         | 20%     |
| Theme Selector (Cookies)         | 15%     |
| **Total**                        | **100%**|

---

## 📤 Submission Instructions
1. Ensure full integration of all features
2. Upload PHP files to **GBLearn**
3. Submit `functions.php` to **my.gblearn.com**
4. Submit **AI Usage Declaration (aud.pdf)** to D2L

---

## 🚫 Plagiarism Notes
- Use meaningful variable names
- Comment thoroughly
- Do not copy-paste from online sources

---

## 📌 Important Notes
- AI Usage Declaration is **mandatory**
- Similarity check will be run on all submissions

---

## Appendix

### Starter Code (Unique ID Generator)
```php
<?php
function getID() {
    $file_name = 'ids';
    if(!file_exists($file_name)) {
        touch($file_name);
        $handle = fopen($file_name, 'r+');
        $id = 0;
    } else {
        $handle = fopen($file_name, 'r+');
        $id = fread($handle, filesize($file_name));
        settype($id, "integer");
    }
    rewind($handle);
    fwrite($handle, ++$id);
    fclose($handle);
    return $id;
}
?>

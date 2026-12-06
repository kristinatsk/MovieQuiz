🇬🇧 English | [🇷🇺 Русский](README.ru.md)
## **MovieQuiz**

**MovieQuiz** is an iOS quiz application featuring movies from IMDb's Top 250 and Most Popular Movies lists.

## **Links**

- [Figma Design](https://www.figma.com/file/l0IMG3Eys35fUrbvArtwsR/YP-Quiz?node-id=34%3A243)
- [IMDb API](https://imdb-api.com/api#Top250Movies-header)
- [Fonts](https://code.s3.yandex.net/Mobile/iOS/Fonts/MovieQuizFonts.zip)

## **App Overview**

MovieQuiz is a single-screen iOS application featuring quizzes based on movies from IMDb's Top 250 and Most Popular Movies lists.

Users answer a series of questions about movie ratings. At the end of each round, the app displays statistics, including the number of correct answers and the user's best results.

The goal is to answer all 10 questions correctly in each round.

## 📱 Features

### Movie Quiz
- Fetch movie information and ratings from the IMDb API.
- Generate quiz questions based on the retrieved data.
- Display movie posters, questions, and two answer options: "Yes" and "No".
- Provide visual feedback: a green border for correct answers and a red border for incorrect ones.
- Automatically move to the next question after one second.
- Allow users to start a new round after completing the previous one.

### Statistics
- Display the number of correct answers in the current round.
- Track the total number of quizzes played.
- Save the user's best score and the date it was achieved.
- Calculate the average accuracy as a percentage.
- Persist statistics between app launches.

### Networking
- Fetch movie data through an API.
- Display a loading indicator while fetching data.
- Handle network request errors.
- Allow users to retry loading data when an error occurs.

## 🛠 Tech Stack

- **Programming Language:** Swift 5
- **UI:** UIKit, Storyboard, Auto Layout
- **Architecture:** MVP (Model–View–Presenter)
- **Networking:** REST API, IMDb API, URLSession, JSONDecoder
- **Concurrency:** GCD (DispatchQueue), completion handlers
- **Data Persistence:** UserDefaults
- **Component Communication:** Delegate Pattern, protocols, closures
- **Testing:** XCTest, Unit Tests, UI Tests

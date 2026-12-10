<!--
**DanielAlmazan/DanielAlmazan** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

<img align="left" width="150" title="Daniel's pixel-art avatar" src="res/pixel-me.svg" alt="Daniel's pixel-art avatar">


```swift
// playground.swift

struct Education {
    let title: String
    let type: String
    let startDate: Date
    let endDate: Date?
    let school: String
    let EQFLevel: Int // European Qualification Framework
    let mainSkills: [String: [String]]
}

struct WorkExperience {
    let company: String
    let role: String
    let startDate: Date
    let endDate: Date?
    let focus: String
    let technologies: [String]
}

struct Dev {
    let name: String
    let middleName: String?
    let surnames: [String]
    let birthdate: Date
    var location: String
    var education: [Education]?
    var workExperience: [WorkExperience]?
    var softSkills: [String]?
}
```

<details open><summary>me.swift</summary> (you can fold me)

```swift
var danielAlmazan = Dev(
    name: "Daniel",
    middleName: "Enrique",
    surnames: ["Almazán", "Sellés"],
    birthdate: Date(timeIntervalSince1970: 707529600), // June 3, 1992
    location: "Alicante, Spain",
    education: [
        Education(
            title: "Multiplatform Application Development",
            type: "Further Education",
            startDate: Date(timeIntervalSince1970: 1661990400), // September 1, 2022
            endDate: Date(timeIntervalSince1970: 1717200000), // June 1, 2024
            school: "I.E.S. San Vicente",
            EQFLevel: 5,
            mainSkills: [
                "C#":  ["OOP", "Entity Framework", "WPF"],
                "Java": ["OOP", "JavaFX", "Threads concurrency", "Hibernate", "SpringBoot"],
                "Android Development": ["Kotlin Activity Views"],
                "DataBases": ["OracleSQL", "PostgreSQL", "MongoDB"],
                "Others": ["Odoo", "Python 3", "Docker"],
            ]
        ),
        Education(
            title: "Web Application Development",
            type: "Further Education",
            startDate: Date(timeIntervalSince1970: 1661990400), // September 1, 2022
            endDate: Date(timeIntervalSince1970: 1717200000), // June 1, 2024
            school: "I.E.S. San Vicente",
            EQFLevel: 5,
            mainSkills: [
                "HTML/CSS": ["HTML 5", "CSS 3", "SASS", "Bootstrap"],
                "JavaScript/TypeScript": ["NodeJS", "NestJS", "Angular 17", "Ionic 7"],
                "PHP": ["Symfony"],
                "Others": ["Docker"],
            ]
        ),
    ],
    workExperience: [
        WorkExperience(
            company: "Square1",
            role: "Mobile Developer",
            startDate: Date(timeIntervalSince1970: 1740960000), // March 3, 2025
            endDate: Date(timeIntervalSince1970: 1779667200), // May 25, 2026
            focus: "Cross-platform development with occasional native iOS and Android work",
            technologies: ["Flutter", "Dart", "Swift", "UIKit", "Kotlin", "Android Activities"]
        ),
    ],
    softSkills: nil
)

danielAlmazan.softSkills = [
    "sense of humor",
    "assertive communication",
    "responsible",
    "good team player",
]

print(danielAlmazan)
```
</details>

## Hello, world! 👋

> MAD (Multiplatform Application Development) and WAD (Web Application Development) 
> are two Further Education Higher Degrees EQF Level 5 in Spain.

I'm Daniel Enrique Almazán Sellés. I studied **Multiplatform & Web Application Development** Higher Degrees
(*EQF Level 5*) at IES San Vicente in Alicante, Spain.

From March 2025 to May 2026, I worked as a **Mobile Developer at Square1**, mainly building apps with Flutter
and occasionally working on native iOS and Android codebases using Swift, UIKit, Kotlin, and Android Activities.


## What I'm working towards

1. Keep building and improving **[Moovsi](https://moovsi.com/)**. Its repository is private, but feel free to ask me for access to the code.
2. Keep building and improving **[MyMattress](https://mymattress.app/)**.

I want to keep growing as a frontend developer, with a particular interest in native iOS development.


## Technical skills

- **Cross-platform mobile:** Flutter, Dart
- **iOS:** Swift, UIKit
- **Android:** Kotlin, Android Activities
- **JavaScript & TypeScript:** Node.js, NestJS, Angular, Ionic
- **C#:** OOP, WPF, Entity Framework
- **Java:** OOP, JavaFX, concurrency, Hibernate, Spring Boot
- **PHP:** Symfony
- **HTML/CSS:** HTML5, CSS3, SASS, Bootstrap
- **Databases:** Oracle SQL, PostgreSQL, MongoDB
- **Others:** Odoo, Python 3, Docker

***


## Contact me

- 📫 **[almazansellesdaniel@gmail.com](mailto:almazansellesdaniel@gmail.com)**
- 📱 **[LinkedIn](https://www.linkedin.com/in/daniel-enrique-almazan-selles-26564715b/)** 

## Selected projects

- 🎬 **[Moovsi](https://moovsi.com/):** Moovsi helps groups of friends decide what to watch with four swipe gestures that sort titles into Superhype, Watchlist, Watched, or Blacklist. It is built natively for iOS and Android with a Go backend, and I develop its iOS app.

  <a href="https://apps.apple.com/es/app/moovsi/id6828976838"><img src="res/app-store-badge.svg" alt="Download on the App Store" height="40"></a>
  <a href="https://play.google.com/store/apps/details?id=app.movsy.android"><img src="res/google-play-badge.png" alt="Get it on Google Play" height="40"></a>

- 🛏️ **[MyMattress](https://mymattress.app/):** Reminds you when to rotate or flip each mattress at home. I built it solo end to end: a Rust backend, an Angular web app, and native Android and iOS apps, with design by [Rayas Malas](https://www.linkedin.com/in/rayas-malas).

  <a href="https://apps.apple.com/es/app/my-mattress/id6814293850"><img src="res/app-store-badge.svg" alt="Download on the App Store" height="40"></a>
  <a href="https://play.google.com/store/apps/details?id=app.catdevs.mymattress"><img src="res/google-play-badge.png" alt="Get it on Google Play" height="40"></a>

- 📦 **[TaskLynx Docs](https://danielalmazan.github.io/home.html):** Documentation website for the final project of the second year of 
MAD and WAD (the repositories will be private until the end of the course). It's a 'multi-subject' project that includes:
  - NestJS REST API + MongoDB
  - SpringBoot REST API + PostgresSQL DB
  - JavaFX Desktop App (for employers)
  - Android App (for employees)

- 📦 **SplaTank:** These are the repositories of the final project of the first year of MAD and WAD. It's a 2D 
local multiplayer game inspired by Nintendo's Splatoon. It's developed in two different platforms:
  - [C# (Mono Game)](https://github.com/DanielAlmazan/MG_SplaTank)
  - [Java (Swing)](https://github.com/DanielAlmazan/J_SplaTank)

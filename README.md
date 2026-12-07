# CPSC 481 Project: PredictFlix: AI Movie Recommender

## 1. Project Description

PredictFlix is an AI-powered movie recommendation system that recommends movies based on a combination of a user's general preferences and their current viewing situation.

Unlike traditional movie recommendation systems that primarily rely on viewing history or favorite genres, PredictFlix considers additional factors such as the user's current mood, available viewing time, preferred genres, and group size. By combining these factors, the application aims to provide movie recommendations that better match the user's needs in a particular situation.

The system uses content-based filtering and cosine similarity to compare movie characteristics with a user's preferences. A context-aware scoring system then adjusts recommendations based on the user's current viewing conditions.

## 2. Group Members

- Timothy Che
- Joshua Larracas
- Luis Moreno
- Chris Nguyen

## 3. System Requirements

The following software and tools are required to compile and run PredictFlix:

| Requirement | Description |
|---|---|
| Operating System | Windows 10/11, Linux, or macOS |
| Programming Language | C++ |
| C++ Standard | C++17 or later |
| Compiler | GCC/G++ or another compatible C++ compiler |
| Libraries | Standard C++ libraries |
| External Frameworks | None required |

A compatible C++ compiler must be installed before building the application.

## 4. Algorithms and Implementation

PredictFlix combines content-based filtering with context-aware scoring to generate movie recommendations.

### Content-Based Filtering

The application compares movie characteristics with the user's preferences to identify movies that may be relevant to them.

The system considers features such as:

- Movie genres
- Directors
- Actors

### Cosine Similarity

Cosine similarity measures how closely a movie's features match a user's preferences. The system uses weighted features when calculating similarity:

| Feature | Weight |
|---|---:|
| Genre | 1.0 |
| Director | 0.8 |
| Actor | 0.6 |

Movies with higher similarity scores are considered stronger matches for the user's general preferences.

### Context-Aware Scoring

After calculating similarity, PredictFlix adjusts its recommendations based on the user's current viewing context.

The application considers:

- **Mood:** Adjusts recommendations based on the user's current mood.
- **Available Time:** Excludes movies that exceed the user's available viewing time and favors movies that fit within the time limit.
- **Desired Genres:** Gives additional consideration to movies matching the user's selected genres.
- **Group Size:** Adjusts recommendations based on whether the user is watching alone or with a group.

The final recommendation score combines the content similarity score with the context multiplier.

## 5. Datasets

PredictFlix can use publicly available IMDb datasets to obtain movie information.

The project uses the following IMDb datasets:

| Dataset | Description |
|---|---|
| `title.basics.tsv` | Contains movie titles, release years, runtimes, and genres. |
| `title.crew.tsv` | Contains director and writer information associated with movies. |

### Dataset Downloads

The datasets can be downloaded from IMDb's official dataset page:

[IMDb Non-Commercial Datasets](https://datasets.imdbws.com/)

Download the following files:

- `title.basics.tsv.gz`
- `title.crew.tsv.gz`

After downloading, extract both compressed files so that the application can access:

- `title.basics.tsv`
- `title.crew.tsv`

Place the extracted files in the same working directory from which the application is launched.

## 6. Installation Instructions

### Step 1: Install a C++ Compiler

Install a compatible C++ compiler for your operating system.

### Step 2: Verify the Compiler Installation

Open a terminal or command prompt and enter:

```bash
g++ --version
```

If the compiler is installed correctly, its version information should appear.

### Step 3: Obtain the Project Files

Download or clone the PredictFlix project repository.

```bash
git clone https://github.com/TimwChe/CPSC-481-Project.git
```

Navigate to the project directory:

```bash
cd CPSC-481-Project
```

Make sure `MovieRecCode.cpp` is located in the directory.

### Step 4: Prepare the IMDb Datasets (Optional)

If using the IMDb datasets, download and extract the required `.tsv.gz` files.

Place the extracted `title.basics.tsv` and `title.crew.tsv` files in the application's working directory.

If the datasets are unavailable, the application can use its built-in sample movie catalog.

## 7. Running the Application

### Step 1: Compile the Program

From the project directory, run:

```bash
g++ -std=c++17 MovieRecCode.cpp -o PredictFlix
```

This command compiles the C++ source file and creates an executable named `PredictFlix`.

### Step 2: Launch the Application

**Windows:**

```bash
PredictFlix.exe
```

**Linux/macOS:**

```bash
./PredictFlix
```

### Step 3: Follow the Application Prompts

Once launched, PredictFlix will guide the user through entering their preferences and viewing situation.

The application asks for information such as:

1. Username
2. Favorite movie genres
3. Previous movie ratings
4. Current mood
5. Available viewing time
6. Desired genres
7. Viewing group size

After collecting the information, the application calculates recommendation scores and displays a ranked list of suggested movies.

## 8. Credentials or Test Accounts

PredictFlix does not require user authentication, account registration, or login credentials.

The application includes a sample user profile for testing:

| Field | Sample Value |
|---|---|
| Username | `Alex_CPSC` |
| Favorite Genres | Sci-Fi, Action, Thriller |
| Inception Rating | 5.0 |
| The Matrix Rating | 4.8 |
| Shutter Island Rating | 4.5 |

The application also includes predefined viewing scenarios that can be used to demonstrate its context-aware recommendation features.

```mermaid
classDiagram
    class Board{
        +List<Kaboo> peripheralKaboos
        +BigKaboo centralKaboo
        +MummyBall mummyBall
        +List<Kirby> kirbyTriplets
        +void StartGame()
        +int CalculateScore()
    }

    class Kaboo{
        +bool isRetracted
        +int hit()
    }

    class BigKaboo --|> Kaboo{
        +StarLauncher starLauncher
    }

    class MummyBall{
        +int hits
        +bool isDefeated
        +void hit()
        +void defeat()
    }

    class Kirby{
        +Expression expression
        +void changeExpression()
    }

    class StarLauncher{
        +void launchUpward()
    }

    class Score{
        +int scoreValue
        +void addScore(int)
    }

    Board --*> Kaboo
    Board --*> BigKaboo
    Board --*> MummyBall
    Board --*> Kirby
    Board --*> Score

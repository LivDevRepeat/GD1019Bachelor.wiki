# Wispy-Woods Land: Lower Board Class Diagram

Based on the Game Design Document provided, the following class diagram has been constructed to visualize the essential components of the lower board in Wispy-Woods Land.

```mermaid
classDiagram
    class LowerBoard {
        +defeatMummyBall()
        +hitKaboo()
        +hitGordow()
        +activateWarpStar()
        +passKirbyTriplet()
        +launchKirby(direction)
        +score(pointValue)
    }

    class MummyBall {
        +hitCount: int
        +pointValue: int = 360
        +isDefeated(): bool
    }

    class Kaboo {
        +hitCount: int
        +pointValueFirstHit: int = 240
        +pointValueSubsequentHits: int = 180
    }

    class BigKaboo {
        +pointValue: int = 480
    }

    class Gordow {
        +pointValue: int = 240
    }

    class KirbyTriplet {
        +expressions: array
        +wakeUpCount: int
    }

    class WarpStar {
        +isActive: bool
    }

    class Scoring {
        +bigKaboo: int = 480
        +gordow: int = 240
        +mummyBall: int = 360
        +mummyBallDefeatBonus: int = M
        +peripheralKabooFirstHit: int = 240
        +peripheralKabooSubsequentHits: int = 180
        +bumper: int = 50
        +inlane: int = 10
        +outlane: int = 200
        +energyDrink: int = 100
    }

    LowerBoard --> MummyBall : contains
    LowerBoard --> Kaboo : contains
    LowerBoard --> BigKaboo : contains
    LowerBoard --> Gordow : contains
    LowerBoard --> KirbyTriplet : contains
    LowerBoard --> WarpStar : contains
    LowerBoard --> Scoring : uses
    BigKaboo --> Kaboo : extends

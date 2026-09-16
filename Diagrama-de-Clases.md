# Diagrama de Clases

<img width="978" height="733" alt="Diagrama sin título drawio" src="https://github.com/user-attachments/assets/13db397d-c8bc-469c-a9d1-3272bd0b086a" />


@startuml

interface Component {
    + calcularConsumo(n : String) : String
}

class Concrete {
    + dron : Dron
    + Concrete(dron : Dron)
    + calcularConsumo(n : String) : String
}

class BateriaComponent {
    - component : Component
    + BateriaComponent(component : Component)
    + calcularConsumo(n : String) : String
}

Component <|.. Concrete
Component <|.. BateriaComponent

BateriaComponent o-- Component : component

Concrete --> Dron : utiliza

@enduml
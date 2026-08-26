@startuml

title Patrones de Diseño - Sistema de Drones

skinparam packageStyle rectangle
' =========================================================
' SERVICIOS
' =========================================================

package "coedupoliservicios" {

    ' =====================================================
    ' PATRÓN BUILDER
    ' =====================================================

    class Builder {

        - id : int
        - serial : String
        - modelo : String
        - peso : double
        - deteccionTermica : boolean

        + id(id : int) : Builder
        + serial(serial : String) : Builder
        + modelo(modelo : String) : Builder
        + peso(peso : double) : Builder
        + deteccionTermica(deteccionTermica : boolean) : Builder
        + build() : Vigilancia
    }

    ' =====================================================
    ' PATRÓN FACTORY
    ' =====================================================

    interface FactoriaDrones {

        + crearDrone() : Dron
    }

    class CrearDronAgricultura {

        + crearDrone() : Dron
    }

    class CrearDronVigilancia {

        + crearDrone() : Dron
    }

    FactoriaDrones <|.. CrearDronAgricultura
    FactoriaDrones <|.. CrearDronVigilancia

    ' =====================================================
    ' PATRÓN SINGLETON
    ' =====================================================

    class Db {

        - instancia : Db
        - conexion : Connection
        - URL : String
        - USUARIO : String
        - CLAVE : String

        - Db()

        + getInstancia() : Db
        - conectar() : Connection
        + getConexion() : Connection
        + cerrarConexion()
    }

    ' =====================================================
    ' PATRÓN PROTOTYPE
    ' =====================================================

    interface Prototype {

        + clonar() : Dron
    }
}
' =========================================================
' DAO
' =========================================================

package "coedupolisw2dao" {

    ' =====================================================
    ' DAO GENÉRICO - PADRE
    ' =====================================================

    interface DAO<T> {

        + crear(objeto : T) : boolean
        + listar() : List<T>
        + buscarPorId(id : int) : T
        + actualizar(objeto : T) : boolean
        + eliminar(id : int) : boolean
    }

    ' =====================================================
    ' DAO DRON
    ' =====================================================

    interface DronDAO {

        + crear(dron : Dron) : boolean
        + listar() : List<Dron>
        + buscarPorId(id : int) : Dron
        + actualizar(dron : Dron) : boolean
        + eliminar(id : int) : boolean
    }

    ' =====================================================
    ' IMPLEMENTACIÓN DAO
    ' =====================================================

    class DronDAOImplementado {

        - conexion : Connection

        + DronDAOImplementado()

        + crear(dron : Dron) : boolean
        + listar() : List<Dron>
        + buscarPorId(id : int) : Dron
        + actualizar(dron : Dron) : boolean
        + eliminar(id : int) : boolean
    }

    DAO <|-- DronDAO
    DronDAO <|.. DronDAOImplementado
}
' =========================================================
' MODELO
' =========================================================

package "coedupolisw2modelo" {

    class Dron {

        - id : int
        - serial : String
        - modelo : String
        - peso : double
    }

    class Agricultura {

        - capacidadTanque : double

        + getCapacidadTanque() : double
        + setCapacidadTanque(capacidadTanque : double)
    }

    class Vigilancia {

        - deteccionTermica : boolean

        + isDeteccionTermica() : boolean
        + setDeteccionTermica(deteccionTermica : boolean)
    }

    Dron <|-- Agricultura
    Dron <|-- Vigilancia
}

' =========================================================
' RELACIONES BUILDER
' =========================================================



Builder ..> Vigilancia : <<crea>>

' =========================================================
' RELACIONES FACTORY
' =========================================================


CrearDronAgricultura ..> Agricultura : <<crea>>
CrearDronVigilancia ..> Vigilancia : <<crea>>

' =========================================================
' RELACIONES DAO
' =========================================================

DronDAOImplementado --> Dron : gestiona
DronDAOImplementado --> Agricultura : gestiona
DronDAOImplementado --> Vigilancia : gestiona

' =========================================================
' RELACIONES SINGLETON
' =========================================================

DronDAOImplementado --> Db : utiliza

' =========================================================
' RELACIONES PROTOTYPE
' =========================================================

Prototype <|.. Dron

Dron ..> Dron : <<clona>>

@enduml
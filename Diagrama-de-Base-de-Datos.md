
<img width="1142" height="801" alt="Untitled (1)" src="https://github.com/user-attachments/assets/0dd09e06-3cad-4f96-815c-d5aeef6dc808" />

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='NO_AUTO_VALUE_ON_ZERO';

-- ------------------------------------------------------
-- 1. Tabla: Piloto (Se crea primero)
-- ------------------------------------------------------
DROP TABLE IF EXISTS `piloto`;
CREATE TABLE `piloto` (
  `id` VARCHAR(50) NOT NULL,
  `nombre` VARCHAR(150) COLLATE utf8mb4_unicode_ci NOT NULL,
  `licencia` VARCHAR(100) COLLATE utf8mb4_unicode_ci NOT NULL,
  `telefono` VARCHAR(45) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ------------------------------------------------------
-- 2. Tabla: Drone (Contiene la llave foránea de Piloto)
-- ------------------------------------------------------
DROP TABLE IF EXISTS `drone`;
CREATE TABLE `drone` (
  `id` VARCHAR(50) NOT NULL,
  `serial` VARCHAR(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `modelo` VARCHAR(100) COLLATE utf8mb4_unicode_ci NOT NULL,
  `peso` DOUBLE NOT NULL,
  `piloto_id` VARCHAR(50) DEFAULT NULL, -- Relación 1:1 mapeada aquí
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_drone_piloto` (`piloto_id`), -- Garantiza que un piloto solo tenga un dron
  CONSTRAINT `fk_drone_piloto` FOREIGN KEY (`piloto_id`) REFERENCES `piloto` (`id`) ON DELETE SET NULL ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ------------------------------------------------------
-- 3. Tabla: Sensor
-- ------------------------------------------------------
DROP TABLE IF EXISTS `sensor`;
CREATE TABLE `sensor` (
  `id` VARCHAR(50) NOT NULL,
  `tipo` VARCHAR(100) COLLATE utf8mb4_unicode_ci NOT NULL,
  `fabricante` VARCHAR(100) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `drone_id` VARCHAR(50) NOT NULL,
  PRIMARY KEY (`id`),
  CONSTRAINT `fk_sensor_drone` FOREIGN KEY (`drone_id`) REFERENCES `drone` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ------------------------------------------------------
-- 4. Tabla: Mision
-- ------------------------------------------------------
DROP TABLE IF EXISTS `mision`;
CREATE TABLE `mision` (
  `id` VARCHAR(50) NOT NULL,
  `nombre` VARCHAR(150) COLLATE utf8mb4_unicode_ci NOT NULL,
  `ubicacion` VARCHAR(255) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `fecha` VARCHAR(100) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ------------------------------------------------------
-- 5. Tabla Intermedia: Mision_Drone
-- ------------------------------------------------------
DROP TABLE IF EXISTS `mision_drone`;
CREATE TABLE `mision_drone` (
  `mision_id` VARCHAR(50) NOT NULL,
  `drone_id` VARCHAR(50) NOT NULL,
  PRIMARY KEY (`mision_id`, `drone_id`),
  CONSTRAINT `fk_mision_drone_mision` FOREIGN KEY (`mision_id`) REFERENCES `mision` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `fk_mision_drone_drone` FOREIGN KEY (`drone_id`) REFERENCES `drone` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ------------------------------------------------------
-- 6. Tabla: Agricultura
-- ------------------------------------------------------
DROP TABLE IF EXISTS `agricultura`;
CREATE TABLE `agricultura` (
  `id` VARCHAR(50) NOT NULL,
  `capacidad_tanque` DOUBLE NOT NULL,
  PRIMARY KEY (`id`),
  CONSTRAINT `fk_agricultura_drone` FOREIGN KEY (`id`) REFERENCES `drone` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ------------------------------------------------------
-- 7. Tabla: Vigilancia
-- ------------------------------------------------------
DROP TABLE IF EXISTS `vigilancia`;
CREATE TABLE `vigilancia` (
  `id` VARCHAR(50) NOT NULL,
  `deteccion_termica` TINYINT(1) NOT NULL,
  PRIMARY KEY (`id`),
  CONSTRAINT `fk_vigilancia_drone` FOREIGN KEY (`id`) REFERENCES `drone` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;

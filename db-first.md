# Concessionario di auto usate

## Schema tabella "Cars"

|  Nome Colonna   |                             Tipo                             |        Attributi        |   Indeex    |
| :-------------: | :----------------------------------------------------------: | :---------------------: | :---------: |
|       ID        |                         UNSIGNED INT                         | NOT NULL AUTO INCREMENT | PRIMARY KEY |
|      brand      |                         VARCHAR(50)                          |        NOT NULL         |    INDEX    |
|      model      |                         VARCHAR(50)                          |        NOT NULL         |    INDEX    |
|   color_paint   |                         VARCHAR(30)                          |          NULL           |             |
| color_intirior  |                         VARCHAR(30)                          |          NULL           |             |
| production_year |                             YEAR                             |        NOT NULL         |             |
|  Km_travelled   |                         INT UNSIGNED                         |        NOT NULL         |    INDEX    |
|      price      |                        DECIMAL(10,2)                         |        NOT NULL         |    INDEX    |
|     n_doors     |                      SMALLINT UNSIGNED                       |        NOT NULL         |             |
|    gear_type    |          ENUM('Manual', 'Automatic', 'Sequential')           |        NOT NULL         |    INDEX    |
|    n_owners     |                           TINYINT                            |   NOT NULL DEFAULT(1)   |             |
|   horse_power   |                      SMALLINT UNSIGNED                       |        NOT NULL         |             |
|   Engine_size   |                      SMALLINT UNSIGNED                       |        NOT NULL         |             |
|     series      |                         VARCHAR(50)                          |          NULL           |             |
|   description   |                             TEXT                             |          NULL           |             |
|    fuel_type    | ENUM('Petrol', 'Diesel', 'LPG', 'CNG', 'Electric', 'Hybrid') |        NOT NULL         |    INDEX    |
|  license_plate  |                           CHAR(7)                            |     NOT NULL UNIQUE     |             |
|     status      |            ENUM('Available', 'Reserved', 'Sold')             |        NOT NULL         |    INDEX    |
|   created_at    |                             DATE                             |  DEFAULT(current time)  |             |
|       VIN       |                           CHAR(17)                           |         UNIQUE          |             |

# 📅 TABELA-CALENDARIO-PBI |

Uma tabela calendário bem estruturada.

## ✅ Código DAX

```DAX
dCalendario =
ADDCOLUMNS(
    CALENDARAUTO(),

    "Ano", YEAR([Date]),
    "Mes Num", MONTH([Date]),
    "Mes Nome", FORMAT([Date],"mmm"),
    "AnoMes", FORMAT([Date],"yyyy-MM"),
    "Trimestre", "T" & QUARTER([Date]),
    "Dia", DAY([Date]),

    "Dia Semana Num", WEEKDAY([Date],2),
    "Dia Semana", FORMAT([Date],"dddd"),

    "Semana Ano", WEEKNUM([Date],2),

    "Dia Util",
        IF(WEEKDAY([Date],2) >= 6,"N","S"),

    "Ano Atual",
        IF(YEAR([Date]) = YEAR(TODAY()),"S","N"),

    "Mes Atual",
        IF(
            YEAR([Date]) = YEAR(TODAY()) &&
            MONTH([Date]) = MONTH(TODAY()),
            "S","N"
        ),

    "Mes Movel",
        DATEDIFF([Date], TODAY(), MONTH)
)

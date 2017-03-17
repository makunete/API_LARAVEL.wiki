La primera crida ens permet accedir a les dades per barris: 

| Request |
| ----- |
| GET /api/barri/{cadena_de_cerca} |

Param | Values | Description
-- | -- | --
cadena_de_cerca | string | Cadena de caràcters per la que buscar en els noms dels barris. 

Aquesta response retorna les dades en format JSON, però podria tenir altres formats (XML, plain text):

| Response : JSON |
| ----- |
| GET /api/barri/{cadena_de_cerca}  |

Param | Values | Description
-- | -- | --
aaa | ffff | Registres de dades: { "dte": int,"barri": string, "quantitat": int  } 

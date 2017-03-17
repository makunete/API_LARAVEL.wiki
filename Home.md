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
res | Array JSON [] | Registres de dades: { "dte": int, "barri": string, "quantitat": int  } 

Per exemple, per buscar les dades del barri de Sant Pere, podriem cercar pel string "Sant": 

<pre><code>$ curl localhost:8000/api/barri/Sant
 [{"dte":1,"barris":"4. Sant Pere, Santa Caterina i la Ribera","quantitat":213},{"dte":2,"barris":"10. Sant Antoni","quantitat":160},{"dte":3,"barris":"17. Sants - Badal","quantitat":114},{"dte":3,"barris":"18. Sants","quantitat":204},{"dte":4,"barris":"20. la Maternitat i Sant Ramon","quantitat":53},{"dte":5,"barris":"25. Sant Gervasi - la Bonanova","quantitat":57},{"dte":5,"barris":"26. Sant Gervasi - Galvany","quantitat":62},{"dte":7,"barris":"39. Sant Gen\ufffds dels Agudells","quantitat":36},{"dte":9,"barris":"60. Sant Andreu","quantitat":190},{"dte":10,"barris":"72. Sant Mart\ufffd de Proven\ufffdals","quantitat":154}]
</code></pre>
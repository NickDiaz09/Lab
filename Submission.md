

## Security Report
- *What I sent*;
I opened the app at http://127.0.0.1:8000/ and sent a request with the query ?name=<script>alert(1)</script>, so the full URL was http://127.0.0.1:8000/vulnerable_echo?name=<script>alert(1)</script>.
- *What happened in the browser*;
The page reflected the input into its HTML, the browser ran the injected script and showed an alert.
- *Why the server was vulnerable*;
The server was vulnerable because it inserted user input into the response without escaping or encoding it.


## Pytest
![pytest](https://github.com/anwitabandaru-gif/anything/actions/workflows/pytest.yml/badge.svg)

![Console Output](pytest.png)
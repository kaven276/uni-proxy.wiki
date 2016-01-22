Welcome to the uni-proxy wiki!

plan
------
* upstream backend support multiple with load-balance and fail-over feature
  - round-robin, with weight
  - hash by ip, BSID cookie, session coercion(but signed cookie made it unneccesary)
  - upstream send wait queue length in headers or trailers to reflect the current load
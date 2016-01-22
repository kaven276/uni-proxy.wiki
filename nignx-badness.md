* buffer to file from backend/upstream
  - cause write/read I/O, more overhead than seize buffer memory for just a while
* cache policy
  - cache policy should be from application need, not system setting
  - cache policy should be smart, check how original service(CPU time, elapsed time, DB time) is too slow or consume too much, the statistic data must send by original servlet
  - cache policy should check current server load, if load is low, fresh and up-to-date response is better than the maybe old cached response
* gzip
  - other zip type is not supported
  - not respect servlet's indicator
  - doesn't support chunked transfer
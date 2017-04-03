# Notes

## Installing celery+redis onto lisa

Following: http://docs.celeryproject.org/en/latest/getting-started/brokers/redis.html

    $ pip install -U "celery[redis]"

Looks like we can use UNIX sockets to communicate. That should work well with LISA -- we don't know
what the network looks like, but we do have a shared file system.


    
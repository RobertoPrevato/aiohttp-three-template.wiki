This section describes why some existing solutions weren't adopted in the aiohttp-three project template.

## Why not aiohttp-security?
A new implementation of authentication and authorization strategies was preferred because:
1. apparently aiohttp-security doesn't implement salt value for passwords stored in database
2. authentication strategy must be abstracted from front end layer; in aiohttp-security things seem to be single layer (presentation layer, business logic and database access code mixed in single places)
3. one of the objectives was to support the separation of the application into logical areas, each supporting its own authentication logic

## Why not Babel?
The recognized standard to implement localization in Python application is using [Babel](http://babel.pocoo.org). However, using Babel requires knowledge that is outside of the scope of this project template (extraction, compilation, babel.cfg, etc.). Therefore this project template implements a simpler model, more intelligible for beginners, supporting only scoped translations and locale files configured comfortably in Python code.

## Why exactly PostgreSQL?
PostgreSQL seems to be the best supported DBMS for use with the latest versions of Python and its features for concurrency (asyncio), including the convenient async / await syntax.

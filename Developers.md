# Directory Structure
- `client/` - all frontend code
    - `src/` 
        - `Components` - react sub components used in pages
        - `Images` - frontend specific images
        - `Pages` - react components that represent whole pages
        - `Styles` - all css files
        - `Tests` - unit & integration tests
        - `TEMPDB` - stub data
        - `Util` - additional utility code
    - `public/`
- `server/` - all backend code
    - `__tests__` - unit & integration tests
    - `controllers/` - logic layer functions for api
    - `data/` - word data
    - `models/` - database schema
    - `routes/` - api routing
- `documentation/` - any additional documentation
- `images/`
- `wordeo_load_test/` - load testing results and files

# Coding Conventions
Each project (client & server) has ESLint configured.
Install the ESLint extension on your IDE to enable the formatter.

### Server Naming Conventions 
* File names are all lower case with - as separators. E.g., file-name.js 
* Variable names follow camel case. E.g., var camelCase; 
* Hardcoded constants are fully capitalized with _ as separators. E.g., const MY_CONST; 
* Server side follows the [Airbnb React/JSX Style Guide](https://github.com/airbnb/javascript/tree/master/react) for code style. 


### Client Naming Conventions 
* Client side also follows the [Airbnb React/JSX Style Guide](https://github.com/airbnb/javascript/tree/master/react). 

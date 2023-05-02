An example of our FPM configuration file:
```json
{ 
    "webroot": "/var/www/html",
    "compiler": {
        "name": "g++",
        "args": ["-std=c++20", "-O3", "-shared", "-fPIC", "--no-gnu-unique", 
                 "-o", "@OBJECT", "@SOURCES", "-lcgicc", "-lsoci_core", "-lsoci_mysql", "-ldl",
                 "-lmysqlclient", "-L/lib/fleropp", "-lfleropp", "-Wl,-rpath=/lib/fleropp", "-I/usr/include/fleropp"]
    },
    "database": {
        "driver": "mysql",
        "host": "db",
        "port": "3306",
        "dbname": "fleropp_test",
        "username": "root",
        "password": "fleropp"
    },
    "endpoints": [
        {
            "path": "/welcome.elf",
            "dependencies": [{
                "object": "obj/WelcomeView.so",
                "sources": [
                    "welcome_view/WelcomeView.cpp"
                ]
            }]
        }]
}
```

The schema for our configuration file:

```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "webroot": {
      "type": "string"
    },
    "compiler": {
      "type": "object",
      "properties": {
        "name": {
          "type": "string"
        },
        "args": {
          "type": "array",
          "items": [
            {
              "type": "string"
            },
            {
              "type": "string"
            },
            {
              "type": "string"
            },
            {
              "type": "string"
            },
            {
              "type": "string"
            },
            {
              "type": "string"
            },
            {
              "type": "string"
            },
            {
              "type": "string"
            },
            {
              "type": "string"
            },
            {
              "type": "string"
            },
            {
              "type": "string"
            },
            {
              "type": "string"
            },
            {
              "type": "string"
            },
            {
              "type": "string"
            },
            {
              "type": "string"
            },
            {
              "type": "string"
            },
            {
              "type": "string"
            }
          ]
        }
      },
      "required": [
        "name",
        "args"
      ]
    },
    "database": {
      "type": "object",
      "properties": {
        "driver": {
          "type": "string"
        },
        "host": {
          "type": "string"
        },
        "port": {
          "type": "string"
        },
        "dbname": {
          "type": "string"
        },
        "username": {
          "type": "string"
        },
        "password": {
          "type": "string"
        }
      },
      "required": [
        "driver",
        "host",
        "port",
        "dbname",
        "username",
        "password"
      ]
    },
    "endpoints": {
      "type": "array",
      "items": [
        {
          "type": "object",
          "properties": {
            "path": {
              "type": "string"
            },
            "dependencies": {
              "type": "array",
              "items": [
                {
                  "type": "object",
                  "properties": {
                    "object": {
                      "type": "string"
                    },
                    "sources": {
                      "type": "array",
                      "items": [
                        {
                          "type": "string"
                        }
                      ]
                    }
                  },
                  "required": [
                    "object",
                    "sources"
                  ]
                }
              ]
            }
          },
          "required": [
            "path",
            "dependencies"
          ]
        }
      ]
    }
  },
  "required": [
    "webroot",
    "compiler",
    "database",
    "endpoints"
  ]
}
```
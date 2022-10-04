An example of our FPM configuration file:
```json
{
    "endpoint": [{
            "uri": "/helloworld.elf",
            "dependencies": [{
                "sharedObject": "helloworld.so",
                "source": [
                    "helloworld1.cpp",
                    "helloworld2.cpp"
                ]
            }]
        },
        {
            "uri": "/haveday.elf",
            "dependencies": [{
                "sharedObject": "haveday.so",
                "source": [
                    "haveday1.cpp",
                    "haveday2.cpp"
                ]
            }]
        }
    ]
}
```

The schema for our configuration file:

```json
{
    "$schema": "https://json-schema.org/draft/2019-09/schema",
    "$id": "http://example.com/example.json",
    "type": "object",
    "default": {},
    "title": "Root Schema",
    "required": [
        "endpoint"
    ],
    "properties": {
        "endpoint": {
            "type": "array",
            "default": [],
            "title": "The endpoint Schema",
            "items": {
                "type": "object",
                "title": "A Schema",
                "required": [
                    "uri",
                    "dependencies"
                ],
                "properties": {
                    "uri": {
                        "type": "string",
                        "title": "The uri Schema",
                        "examples": [
                            "/helloworld.elf",
                            "/haveday.elf"
                        ]
                    },
                    "dependencies": {
                        "type": "array",
                        "title": "The dependencies Schema",
                        "items": {
                            "type": "object",
                            "title": "A Schema",
                            "required": [
                                "sharedObject",
                                "source"
                            ],
                            "properties": {
                                "sharedObject": {
                                    "type": "string",
                                    "title": "The sharedObject Schema",
                                    "examples": [
                                        "helloworld.so",
                                        "haveday.so"
                                    ]
                                },
                                "source": {
                                    "type": "array",
                                    "title": "The source Schema",
                                    "items": {
                                        "type": "string",
                                        "title": "A Schema",
                                        "examples": [
                                            "helloworld1.cpp",
                                            "helloworld2.cpp",
                                            "haveday1.cpp",
                                            "haveday2.cpp"
                                        ]
                                    },
                                    "examples": [
                                        ["helloworld1.cpp",
                                            "helloworld2.cpp"
                                        ],
                                        ["haveday1.cpp",
                                            "haveday2.cpp"
                                        ]
                                    ]
                                }
                            },
                            "examples": [{
                                "sharedObject": "helloworld.so",
                                "source": [
                                    "helloworld1.cpp",
                                    "helloworld2.cpp"
                                ]
                            },
                            {
                                "sharedObject": "haveday.so",
                                "source": [
                                    "haveday1.cpp",
                                    "haveday2.cpp"
                                ]
                            }]
                        },
                        "examples": [
                            [{
                                "sharedObject": "helloworld.so",
                                "source": [
                                    "helloworld1.cpp",
                                    "helloworld2.cpp"
                                ]
                            }],
                            [{
                                "sharedObject": "haveday.so",
                                "source": [
                                    "haveday1.cpp",
                                    "haveday2.cpp"
                                ]
                            }]
                        ]
                    }
                },
                "examples": [{
                    "uri": "/helloworld.elf",
                    "dependencies": [{
                        "sharedObject": "helloworld.so",
                        "source": [
                            "helloworld1.cpp",
                            "helloworld2.cpp"
                        ]
                    }]
                },
                {
                    "uri": "/haveday.elf",
                    "dependencies": [{
                        "sharedObject": "haveday.so",
                        "source": [
                            "haveday1.cpp",
                            "haveday2.cpp"
                        ]
                    }]
                }]
            },
            "examples": [
                [{
                    "uri": "/helloworld.elf",
                    "dependencies": [{
                        "sharedObject": "helloworld.so",
                        "source": [
                            "helloworld1.cpp",
                            "helloworld2.cpp"
                        ]
                    }]
                },
                {
                    "uri": "/haveday.elf",
                    "dependencies": [{
                        "sharedObject": "haveday.so",
                        "source": [
                            "haveday1.cpp",
                            "haveday2.cpp"
                        ]
                    }]
                }]
            ]
        }
    },
    "examples": [{
        "endpoint": [{
            "uri": "/helloworld.elf",
            "dependencies": [{
                "sharedObject": "helloworld.so",
                "source": [
                    "helloworld1.cpp",
                    "helloworld2.cpp"
                ]
            }]
        },
        {
            "uri": "/haveday.elf",
            "dependencies": [{
                "sharedObject": "haveday.so",
                "source": [
                    "haveday1.cpp",
                    "haveday2.cpp"
                ]
            }]
        }]
    }]
}
```
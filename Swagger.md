
```json
{
    "info": {
        "title": "API title",
        "version": "0.0.1"
    },
    "swagger": "2.0",
    "produces": [
        "application/json"
    ],
    "host": "hahow-backend-b2b-q3.fly.dev",
    "basePath": "/api",
    "tags": [
        {
            "name": "courses",
            "description": "Operations about courses"
        }
    ],
    "paths": {
        "/v1/courses/{id}": {
            "get": {
                "description": "Create a new course",
                "produces": [
                    "application/json"
                ],
                "parameters": [
                    {
                        "in": "path",
                        "name": "id",
                        "description": "Course ID",
                        "type": "string",
                        "required": true
                    }
                ],
                "responses": {
                    "200": {
                        "description": "Create a new course"
                    }
                },
                "tags": [
                    "courses"
                ],
                "operationId": "getV1CoursesId"
            },
            "delete": {
                "description": "Delete a course",
                "produces": [
                    "application/json"
                ],
                "parameters": [
                    {
                        "in": "path",
                        "name": "id",
                        "description": "Course ID",
                        "type": "string",
                        "required": true
                    }
                ],
                "responses": {
                    "204": {
                        "description": "Delete a course"
                    }
                },
                "tags": [
                    "courses"
                ],
                "operationId": "deleteV1CoursesId"
            }
        },
        "/v1/courses/all": {
            "get": {
                "description": "Create a new course",
                "produces": [
                    "application/json"
                ],
                "responses": {
                    "200": {
                        "description": "Create a new course"
                    }
                },
                "tags": [
                    "courses"
                ],
                "operationId": "getV1CoursesAll"
            }
        },
        "/v1/courses": {
            "patch": {
                "description": "update a new course",
                "produces": [
                    "application/json"
                ],
                "consumes": [
                    "application/json"
                ],
                "parameters": [
                    {
                        "in": "formData",
                        "name": "course[id]",
                        "description": "Course identifier",
                        "type": "string",
                        "required": true
                    },
                    {
                        "in": "formData",
                        "name": "course[course_name]",
                        "description": "Name of the course",
                        "type": "string",
                        "required": false
                    },
                    {
                        "in": "formData",
                        "name": "course[instructor_name]",
                        "description": "Name of the instructor",
                        "type": "string",
                        "required": false
                    },
                    {
                        "in": "formData",
                        "name": "course[course_description]",
                        "description": "Description of the course",
                        "type": "string",
                        "required": false
                    },
                    {
                        "in": "formData",
                        "name": "course[chapters][id]",
                        "description": "Chapter identifier",
                        "type": "array",
                        "required": true,
                        "items": {
                            "type": "string"
                        }
                    },
                    {
                        "in": "formData",
                        "name": "course[chapters][chapter_name]",
                        "description": "Name of the chapter",
                        "type": "array",
                        "required": false,
                        "items": {
                            "type": "string"
                        }
                    },
                    {
                        "in": "formData",
                        "name": "course[chapters][units][id]",
                        "description": "Unit identifier",
                        "type": "array",
                        "required": true,
                        "items": {
                            "type": "string"
                        }
                    },
                    {
                        "in": "formData",
                        "name": "course[chapters][units][unit_name]",
                        "description": "Name of the unit",
                        "type": "array",
                        "required": false,
                        "items": {
                            "type": "string"
                        }
                    },
                    {
                        "in": "formData",
                        "name": "course[chapters][units][unit_description]",
                        "description": "Description of the unit",
                        "type": "array",
                        "required": false,
                        "items": {
                            "type": "string"
                        }
                    },
                    {
                        "in": "formData",
                        "name": "course[chapters][units][unit_content]",
                        "description": "Content of the unit",
                        "type": "array",
                        "required": false,
                        "items": {
                            "type": "string"
                        }
                    },
                    {
                        "in": "formData",
                        "name": "course[chapters][units][unit_order]",
                        "description": "Order of the unit",
                        "type": "array",
                        "required": false,
                        "items": {
                            "type": "integer",
                            "format": "int32"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "update a new course"
                    }
                },
                "tags": [
                    "courses"
                ],
                "operationId": "patchV1Courses"
            },
            "post": {
                "description": "Create a new course",
                "produces": [
                    "application/json"
                ],
                "consumes": [
                    "application/json"
                ],
                "parameters": [
                    {
                        "in": "formData",
                        "name": "course_info[course_name]",
                        "description": "Course name",
                        "type": "string",
                        "required": true
                    },
                    {
                        "in": "formData",
                        "name": "course_info[instructor_name]",
                        "description": "Instructor name",
                        "type": "string",
                        "required": true
                    },
                    {
                        "in": "formData",
                        "name": "course_info[course_description]",
                        "description": "Course description",
                        "type": "string",
                        "required": true
                    },
                    {
                        "in": "formData",
                        "name": "course_info[chapters][chapter_order]",
                        "description": "Chapter order",
                        "type": "array",
                        "required": true,
                        "items": {
                            "type": "integer",
                            "format": "int32"
                        }
                    },
                    {
                        "in": "formData",
                        "name": "course_info[chapters][chapter_name]",
                        "description": "Chapter name",
                        "type": "array",
                        "required": true,
                        "items": {
                            "type": "string"
                        }
                    },
                    {
                        "in": "formData",
                        "name": "course_info[chapters][units][unit_order]",
                        "description": "Unit order",
                        "type": "array",
                        "required": true,
                        "items": {
                            "type": "integer",
                            "format": "int32"
                        }
                    },
                    {
                        "in": "formData",
                        "name": "course_info[chapters][units][unit_name]",
                        "description": "Unit name",
                        "type": "array",
                        "required": true,
                        "items": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "201": {
                        "description": "Create a new course"
                    }
                },
                "tags": [
                    "courses"
                ],
                "operationId": "postV1Courses"
            }
        }
    }
}
```


```
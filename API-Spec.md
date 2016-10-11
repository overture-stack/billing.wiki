Copy the contents into http://editor.swagger.io/

```yaml
swagger: '2.0'
info:
  title: Billing UI
  version: "1.0.0"
basePath: /api
produces:
  - application/json
paths:
  /projects:
    get:
      security:
        - token: []
      responses:
        200:
          description: Projects the current session has access to
          headers:
            authorization:
              description: A fresh authorization token
              type: string
          schema:
            type: array
            items:
              type: object
              properties:
                id:
                  type: string
                name:
                  type: string

  /reports:
    get:
      security:
        - token: []
      summary: Reports
      parameters:
        - name: bucket
          in: query
          description: Determines how data gets bucketed across the time dimension.
          required: false
          default: monthly
          type: string
          enum:
            - daily
            - weekly
            - monthly
            - yearly
        - name: fromDate
          description: Format of YYYY-MM-DD
          in: query
          required: true
          type: string
        - name: toDate
          description: Format of YYYY-MM-DD
          in: query
          required: true
          type: string
        - name: projects
          in: query
          required: false
          description: A comma separated string that contains an array of project ids. Returns report with all projects if empty
          type: array
          items:
            type: string
      responses:
        200:
          description: Returns the report
          headers:
            authorization:
              description: A fresh authorization token
              type: string
          schema:
            type: array
            items:
              $ref: '#/definitions/Report'
        default:
          description: Unexpected error
          schema:
            $ref: '#/definitions/Error'
securityDefinitions:
  token:
    type: apiKey
    in: header
    name: authorization
definitions:
  Report:
    type: object
    properties:
      fromDate:
        type: string
      toDate: 
        type: string
      bucket:
        type: string
        enum:
          - daily
          - weekly
          - monthly
          - yearly
      entries:
        type: array
        items:
          $ref: '#/definitions/LogItem'

  LogItem:
    type: object
    properties:
      fromDate:
        type: string
      toDate: 
        type: string
      user:
        type: string
      projectId:
        type: string
      cpu:
        type: integer
      volume:
        type: integer
      image:
        type: integer

  Error:
    type: object
    properties:
      code:
        type: integer
        format: int32
      message:
        type: string
      fields:
        type: string

```
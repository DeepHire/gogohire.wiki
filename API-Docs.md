# Routes
## api/login (GET)
### SEND
- company_name
- password
### RECEIVE
- state : "success/fail"
- message : "\<descriptive message\>"

## api/register (POST)
### SEND
- company_name
- password
### RECEIVE
- state : "success/fail"
- message : "\<descriptive message\>"

## api/create_job (POST)
### SEND
- company_name
- name
- description
- questionnaire_id
### RECEIVE
- state : "success/fail"
- message : "\<descriptive message\>"

## api/get_jobs (GET)
### SEND
- company_name
### RECEIVE
- jobs : [{name : value, id : value, company_id : value, questionnaire_id : value, description : value}, ..., {...}]

## api/get_job (GET)
### SEND
- company_id
- job_id
### RECEIVE
- {name : value, id : value, company_id : value, questionnaire_id : value, description : value}

## api/get_applicants (GET)
### SEND
- company_id
- job_id
### RECEIVE
- {name : value, id : value, job_posting_id : value, resume : value}

## api/create_applicants (POST)
### SEND
- company_name
- job_id
- [{name : value, resume : value}, ..., {...}]
### RECEIVE
- state : "success/fail"
- message : "\<descriptive message\>"

## api/create_applicant (POST)
### SEND
- company_name
- job_id
- {name : value, resume : value}
### RECEIVE
- state : "success/fail"
- message : "\<descriptive message\>"



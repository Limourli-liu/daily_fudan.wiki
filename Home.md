Welcome to the daily_fudan wiki!

Q1：How to fix out of "[remote rejected] master -> master (refusing to allow a GitHub App to create or update workflow `.github/workflows/main.yml` without `workflows` permission) "?
A1: 
1、open URL https://github.com/settings/tokens
2、create a token with all scopes and set Expiration to 'no expiration date'
3、create secrets "GH_PAT" with the created token 
4、https://github.com/Limour-dev/daily_fudan/actions as an example

Q2：How to use my own schedule?
A2:
1、determine your SCHEDULE for AM, such as "20 23" which means actions will run at a time in 20-23 (UTC)
2、determine your SCHEDULE for PM, such as "5 9" which means actions will run at a time in 5-9 (UTC)
3、determine your SCHEDULE for update SCHEDULE, such as "4 20" which means SCHEDULE will be updated when actions run at a time in 4-20 (UTC)
4、create secrets "SCHEDULE" with "am_inf am_sup pm_inf pm_sup t_inf t_sup" such as "20 23 5 9 4 20"
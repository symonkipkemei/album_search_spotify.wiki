### 1. Access the activate script
Open venv directory > bin directory > activate script (highlighted in yellow)


![image](https://user-images.githubusercontent.com/85394343/192132724-39f26cf5-ab4b-494a-9437-f941c9a077d0.png)

### 2. Deactivate section
 1. Move to deactivate section
 2. Unset virtual environment variable (The placeholder name is OAUTH_TOKEN) you can give it another name.
```
# Unset OAuth token
unset OAUTH_TOKEN
```


![image](https://user-images.githubusercontent.com/85394343/192132867-55de0947-0ad7-44c5-8e52-8b37ea97aff8.png)
![image](https://user-images.githubusercontent.com/85394343/192133014-9f4b283a-bb9c-462b-9612-98ebf31d91c6.png)



### 3. Activate section
 1. Scroll to the bottom of the activate script
 2. Hardcode the value of the environment variable (OAUTH_TOKEN) you declared in the deactivate section.
 3. The value of the variable will be the token derived from spotify API below.


```
export OAUTH_TOKEN="value_of_oauth_token_derived_from_spotify_api"
```
![image](https://user-images.githubusercontent.com/85394343/192133455-61816fd6-ed5b-49fa-ae6b-74dd742e3003.png)


### 4. Save the activate script
ctrl + s

### 5. Access the token from your code

1. import os
2. Retrieve the value of auth_token environment variable using the os module and store in a variable

```
authorization_token = os.environ["AUTH_TOKEN"]
```
### 6. deactivate and reactivate the virtual environment
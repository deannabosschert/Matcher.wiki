
## Research for client side XMLhttp requests (AJAX)

I found that refreshing/redirecting on each post request from a form does not provide the user experience i want, to do this i need some client side function that waits for a response from my server in case something went wrong, thats where AJAX (Asynchronous JavaScript And XML) comes in. AJAX is a XMLHttpRequest object which can send requests to the server and wait for a response, i a using this technology to show the suer an error which originates from a dataManager module on the server.

I wanted to include some functionality which checks the users login credentials on the server before logging the user in, this required me to check the data on the server without the form submitting and refreshing the page.

To do this ive included some client side js which sends a request through http which i then intercept on the server and send a response back manually.

```javascript
async function login(form) {
  xhr = new XMLHttpRequest()
  event.preventDefault()

  ------
  bodyData object here
  ------

  try {
    xhr.open('POST', url)
    xhr.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded')

    xhr.onload = function() {
      if (this.status == 200) {
        if (this.responseText === "logged in") {
          window.location.replace("/")
        } else {
          errorDisplay.innerHTML = this.responseText
        }
      } else {
        console.log(this.responseText)
      }
    }
  } catch (e) {
    console.log(e)
  }
}

xhr.send(bodyData)
```

This function is asynchronous because it has to wait for the request to be handled by the server, on the server i intercept this request with `.post('/login', dataManager.logIn)` which calls the module (dataManages.js) i wrote to check if the users submitted email is present in the "users" collection which is a static json file which i have yet te replace with my mongoDB cluster.
If the server responds with a responseText "logged in" the user is redirected to the home page but with a session assigned (see the function below).

### dataManager.login
```javascript
fs.readFile(jsonFile, (err, content) => {
      if (err) return console.log(err)
      const contentJSON = JSON.parse(content)
      dataManager.checkIfExists(req, res, contentJSON).then(function(result) {
        const user = contentJSON.users.find(x => x.email === email)
        if (result) {
          if (user.password === password) {
            req.session.user = user
            res.send("logged in")
          } else {
            res.send("wrong password")
          }
        } else {
          res.send("user doesnt exist")
        }
      })
    })
```

### refactored login with database connection
```javascript
const correspondingData = await User.findOne({
      email: email
    }).exec((error, data) => {
      if (error) {
        console.log(error)
      } else if (data) {
        argon2.verify(data.password, password).then(verified, data).then(function(result) {
          req.session.userData = data
          res.send(result)
        })
      } else {
        res.send("user doesnt exist")
      }
    })
```

In this function the data from the users.json is checked with another function `dataManager.checkIfExists` which checks if the email is present in the json file, (i also use this function i the registration progress to check if an email address is already in use) and then compares the submitted password with the password present in the database to login the user.

## The login screen:
![xlogin](https://user-images.githubusercontent.com/36195440/118395688-f9855780-b64b-11eb-9048-23f51aa82b00.gif)

## Registering:
![xregister](https://user-images.githubusercontent.com/36195440/118395706-1d489d80-b64c-11eb-9703-237d8112ece2.gif)

## registering and loggin in/out
![xfunctionality](https://user-images.githubusercontent.com/36195440/118395841-d313ec00-b64c-11eb-9ae9-42a8d3c3fd9e.gif)

## updating data through AJAX
![xupdate](https://user-images.githubusercontent.com/36195440/119790975-affefd00-bed4-11eb-8e01-871a9c3c0d4a.gif)
Ive used AJAX on every field of the account form to update its key, i find and update the data based on the email that is stored within the seesion thats assigned when a user logged in.

### client side
```javascript
async function updateAccount(element, toUpdate, value) {
  xhr = new XMLHttpRequest()

  const url = `/updateAccount`

  let data = {
    [toUpdate]: value
  }

  let bodyData = []

  for (property in data) {
    const encodedKey = encodeURIComponent(property)
    const encodedValue = encodeURIComponent(data[property])
    bodyData.push(encodedKey + "=" + encodedValue)
  }

  bodyData = bodyData.join("&")

  try {
    xhr.open('POST', url)
    xhr.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded')
    updateDisplay.innerHTML = ""
    element.classList.remove('updated')

    xhr.onload = function() {
      if (this.responseText === "data has been updated") {
        element.classList.add('updated')
      } else {
        updateDisplay.innerHTML = "something went wrong with your update..."
      }
    }
    xhr.send(bodyData)
  } catch (e) {
    console.log(e)
  }
}
```


### server side
```javascript
updateAccount: async function(req, res) {
    const filter = {
      email: req.session.userData.email
    }
    const updateData = await User.findOneAndUpdate(filter, req.body, {
      new: true
    }).exec((error, data) => {
      req.session.userData = data
      res.send("data has been updated")
    })
  },
```

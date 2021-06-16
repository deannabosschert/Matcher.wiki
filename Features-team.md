# Features
> src: danielvandervelde

I decided to make a small page just to show the features and everything they need to work.  
I've divided the features over these pages:

* [Register](#Register)
* [Overview](#Overview)
* [Profile](#Profile)
* [Matches](#Matches)

## Register

**Feature:** Registering a user.  

<kbd>![register screen prototype](https://raw.githubusercontent.com/DanielvandeVelde/Matcher/master/docs/protoRegister.png "register screen prototype")</kbd>
**Register screen**

Registering was the first feature I really wanted to create and it became larger when the project became bigger.  
The page itself is mostly a semantic form with a fieldset and a legend and can be viewed [here](https://github.com/DanielvandeVelde/Matcher/blob/main/views/register.hbs)  
The form has its own requirements and will validate itself.  
If there is any validation that needs to be done serverside it will also send a message back to the user stating the message of what went wrong.  

<kbd>![register help screen prototype](https://raw.githubusercontent.com/DanielvandeVelde/Matcher/master/docs/protoRegisterHelp.png "register help screen prototype")</kbd>
**Register screen**

Register also has a feature to remind the user that a password needs to be unique.  
I thought of adding more, since I liked seeing that in my research but I didn't have any good places except for on the password label.   
Other fields like e-mail wouldnt need a reminder what an e-mail looks like and would get validated by the input & form themselves.  

### Progressive enhancement

<kbd>![register screen prototype no javascript](https://raw.githubusercontent.com/DanielvandeVelde/Matcher/master/docs/protoRegisterNoJS.png "register screen prototype no javascript")</kbd>
**Register screen without JS**

There is progressive enhancement where if the user has any javascript the input fields are hidden and instead a map is shown.  
This map is made with Leaflet using Mapbox and OpenStreetMaps.  
The user can click to place a marker (or touch if using a tablet or phone) and click to remove it.  
Once the submit button is pressed, client-side javascript takes the values of the marker and inserts them into the form so they can be posted.  

```js
hideInputs = () => {
  const latlabel = document.getElementById("latlabel");
  const lnglabel = document.getElementById("lnglabel");
  latlabel.style.display = "none";
  lnglabel.style.display = "none";
};

document.getElementById("form").onsubmit = () => {
  if (marker) {
    let lat = document.getElementById("lat");
    let lng = document.getElementById("lng");
    lat.value = marker._latlng.lat;
    lng.value = marker._latlng.lng;
  }
};
```

Once the form is submitted the server catches the form and sends these using and according to the Mongoose model/User schema specification to MongoDB.  
The password gets hashed and the rest of the information gets put into the database.  
The database structure can be found [here](https://github.com/DanielvandeVelde/Matcher/wiki/Database%20Structure) or at the sidebar.  
With this information the user is properly registered and has an account.  
They can then use the login-form to log-in to the application and view everything inside.  

## Overview

**Feature:** Viewing other users based on criteria  

<kbd>![Overview screen prototype](https://raw.githubusercontent.com/DanielvandeVelde/Matcher/master/docs/hero.png "Overview screen prototype")</kbd>
**Overview screen**

The overview was the most fun to create database-wise.  
I had never worked with Mongoose before and structuring the queries was a lot of fun.  
At first I tried my hand with creating queries for the register-part of the application and the overview was just a `.find()`-dump of all the users.  

With the use of the latitude and longitude [GeoJSON](https://mongoosejs.com/docs/geojson.html) I could request Mongoose for users near the one currently viewing the overview.  
With Mongoose I could set up a Point Schema and make GeoSpatial queries.  
I created a 2dsphere Index and with that I was ready to use some cool MongoDB query operators.  
I used [$near](https://docs.mongodb.com/v4.0/reference/operator/query/near/#op._S_near) for which I could give a couple of parameters that could get data from the database that fit those criteria.  
```
{
   <location field>: {
     $near: {
       $geometry: {
          type: "Point" ,
          coordinates: [ <longitude> , <latitude> ]
       },
       $maxDistance: <distance in meters>,
       $minDistance: <distance in meters>
     }
   }
}
```

I set the max-distance to something I felt comfortable with.  
For travelling and viewing the most users the `$maxDistance` would be set to 250000 meters or 250km.  
This allowed most users to not only view one city but also the area around it.  
In the case of The Netherlands, you basically envelop the entire thing.  

After I had that query sorted I added more to the registration form to keep things interesting for me.  
I tried out these queries, succeeded so I wanted to attempt more and preferably more difficult queries.
It was possible to chain queries by just mentioning them in the parameter-object of the `.find({})` request.  
I used the option `$ne` which stands for 'not equal' to exclude the user themselves from any query (which could happen).  
I added the viewing users gender to the preference area, to find users that had a preference for the viewers gender.  
However since there are also users that don't have a preference I used `$in` which checks for users that have either the viewing users gender or 'No preference'.  
Lastly if the viewing user themselves had a preference it would be added to the request as well.  
This I couldn't chain in the same way (or couldn't find it...) and I created an if-statement:

```js
const request {<other params>}

if (req.user.looking !== "No preference") {
  request["gender"] = req.user.looking;
}

User.find(request).exec(() => {});
```

That completely structures the request we're making to create the information on the overview.  

### Progressive enhancement

Without the map the user still has the informations how many users were found and a list where they can click to view the profiles of those users.  
To make it easier for the user with Javascript I also added a [colored marker](https://github.com/pointhi/leaflet-color-markers) to show the user where they themselves have put the pin.  
This felt unneeded for pages like the profile, but when there are a lot of pins visible on the overview-map it would be nice to easily see where you stated you wanted to go to.  
To add the user information to the template I concatenated that information to the current information that's being send to the templating engine:
```js
const content = [req.user].concat(databaseData);
```
Which put the user's data as first in the list for the overview. 
Using the helpers I have created this first item would always be the one that would be shown in red.  

The map also has the extra benefit of clicking on the markers to view the name of the user that placed it.  
I could've added more information there but it felt like just showing the name and making it a link was enough to not make the UI/UX too cluttered or difficult.  
When clicking on the link it will smoothly scroll you to the place in the list of that user and highlight it.  
The user can then click it as a form of confirmation that they really want to go there.  

## Profile

**Feature:** Viewing and updating a profile.

<kbd>![Profile screen 1 prototype](https://raw.githubusercontent.com/DanielvandeVelde/Matcher/master/docs/protoProfile1.png "Profile screen 1 prototype")</kbd>
**Profile screen**

When a non-user is viewing a profile they get a message stating that they need to sign-up before viewing other profiles.  
If anyone tries to edit a profile that isn't theirs they get send back to the profile of that user.  
If there is no user for that username, only a logged-in user will be told that information.  
Also if a user sends a profile update request it will always update their profile.

```hbs
{{#if user}}
  {{#if profile}}
    <h1>Profile of {{profile._doc.username}}</h1>
    {{#if owner}}
      <i>This is how others view your profile<a
          href="/edit/{{user._doc.username}}"
        >Edit</a></i>
    {{/if}}
    <p>Member since: {{{formatDate profile._doc.date}}}</p>
    <p>Name: {{profile._doc.name}}</p>
    <p>Age: {{profile._doc.age}}</p>
    <p>Gender: {{profile._doc.gender}}</p>
    <p>Looking for: {{profile._doc.looking}}</p>
    <h2>Their favorite spot is:
      {{{calculateDistance user profile}}}
      km away from yours!</h2>
    <section id="mapContainer"></section>
    <a href="mailto:{{profile._doc.email}}">Send an email to:
      {{profile._doc.email}}</a>
    <script src="/js/createLeafletMap.js"></script>
    {{{mapFunctionalities profile false false}}}
  {{else}}
    <h1>Profile not found</h1>
    <p>No user found with that username</p>
  {{/if}}
{{else}}
  <p>Please sign-up to view information about one of our users</p>
{{/if}}
```

As you can see viewing a profile uses a couple of helpers that create an interesting looking profile.  
While registering the database also stores the date that the profile is created.  
This will be shown on the user's profile thanks to a handy little helper I wrote that creates something human readable from a datestring.  
```js
//Example of dateHelper
const exampleDateStringFromDatabase = "2021-05-14T12:12:12.231+00:00";
handlebarsHelpers.formatDate = ( exampleDateStringFromDatabase ) => {
  const options = {
    year: "numeric",
    month: "long",
    day: "numeric",
  };
  const readableDate = date.toLocaleDateString(undefined, options);
  return readableDate; //14 May 2021
};
```

<kbd>![Own profile screen prototype](https://raw.githubusercontent.com/DanielvandeVelde/Matcher/master/docs/protoOwnProfile.png "Own Profile screen prototype")</kbd>
**Own profile screen**

I created some basic code to check if the profile a user was looking at was their own.  
With this information I show an edit-button where they can edit their profile.  
When pressed they will go to a different route where they can edit their profile information with the help of a form (and a map when javascript is enabled).  

<kbd>![Update Profile screen prototype](https://raw.githubusercontent.com/DanielvandeVelde/Matcher/master/docs/protoUpdateProfile.png "Update profile screen prototype")</kbd>
**Update profile screen**

After pressing the 'Update' button their profile will be updated and they will be send to their new and improved profile.  
If someone else attempts to edit someone's profile they will be send back to that users profile, if they attempt to POST information, their own information will be altered instead. (That seemed like a funny/good way to discourage that behaviour).  

### Progressive enhancement

Next to that I also had the pleasure of finding a [Stack overflow question from 2008](https://stackoverflow.com/a/21623206) that helped me solve another part of progressive enhancement I had.  
I wanted to tell the viewer of a profile what spot that user had picked to go to.  
With the answer from this question I could create a helper that could tell the distance between those two latitude and longitudes.  
According to the answer it wouldn't be perfect, but it's close enough for what I'm using.  

## Matches

Matching was a feature I wanted and quickly added in the last week.  
It's far from perfect in coding, but it works nicely in usage.  
If I had more time I'd love to refactor the code and showcase it here, for now... I'm still a bit ashamed.  

<kbd>![Matches screen prototype](https://raw.githubusercontent.com/DanielvandeVelde/Matcher/master/docs/protoMatches.png "Matches screen prototype")</kbd>
**Matches screen**

This is the overview for all the matches.  
It's very similar to the overview, because why change a winning formula?  
This shows all the users that wants to match with the handsome user thats viewing this screen.  
Unlike the overview this one shows all users, no matter how far away they are.  
So even if a user changes their pin, they will still show up here.  
how matching on the profile I will discuss in this next screen.  

<kbd>![Profile screen prototype](https://raw.githubusercontent.com/DanielvandeVelde/Matcher/master/docs/protoProfile1.png "Profile screen prototype")</kbd>
**Ask Profile screen**

When viewing the profile of an other user the user will be presented with an option to 'Ask to send messages".   
Once pressed the user will be put in the 'liked' list of that user.  
That user is then able to view the other user in their 'matches' and can choose to either accept this request or ignore it.  

<kbd>![Profile screen prototype](https://raw.githubusercontent.com/DanielvandeVelde/Matcher/master/docs/protoProfile2.png "Profile screen prototype")</kbd>
**Retract Profile screen**

If the viewing user has liked the profile of a user without any reciprocation the button will say 'retract request'.  
This is so if the user changes their mind, they can always retract their request and not show up for the user.  

<kbd>![Profile screen prototype](https://raw.githubusercontent.com/DanielvandeVelde/Matcher/master/docs/protoProfile3.png "Profile screen prototype")</kbd>
**Accept Profile screen**

Once a user views the profile of a user that has already liked them but they haven't accepted yet they will see this screen.  
A big green button is visible to show something out of the ordinary.  
The user can then choose to accept the match or ignore it.  

<kbd>![Profile screen prototype](https://raw.githubusercontent.com/DanielvandeVelde/Matcher/master/docs/protoProfile4.png "Profile screen prototype")</kbd>
**Match Profile screen**

Once both users have accepted both users will see the other's e-mail on their profile.  
This button links to their e-mail program of choice and let them send messages to eachother.  
With more time I would've loved to make this a chat function, but for now e-mail will do.  
Under the big e-mail button there's a red button to remove the match.  
This will be a removal from one side and if one user removes the other they will see the green 'accept' button for if they change their mind.  
# Meetings  

We hebben (naast de meetings in het kanaal van Team 5), online teammeetings met ons Dream Team gehad op de volgende data:
- 16-04-2021 bespreken aanpak
- 11-05-2021 plan concreet maken
- 25-05-2021 featureverdeling

## 25-05-21  
Uit deze meeting is onderstaand takenlijstje voortgekomen.

### TODO  

- [ ] Remove Leaflet JS and CSS from head on unneeded pages like "/home" and "login".
- [x] Improve input accessibility registration-page (display:none instead of visibility)
- [x] Implement build-scripts (gzip, auto-prefixer, babel etc.)
- [x] CSS to SCSS (+ map)
- [ ] Proper error-handling (not only for registration-page)
- [x] PWA (+ improve accessibility, render-blocking etc) (alleen maar gedaan op stage lmao)
- [ ] Working with states (empty, loading etc)
- [ ] Images (minify?)
- [ ] Profile Delete feature (heb ik al)
- [x] Issues/wiki page for all code conventions/commit strategies/branch troep
- [x] ESLint file for formatting & code consistency
- [x] Favicon
- [x] Update Heroku
- [x] Add research?
- [ ] Refactoren van code (vind ik leuk) (vind ik ook wel leuk)
Password hashing (heb ik al)
- [x] Implement AJAX to check login credentials before submitting
- [ ] Images opslaan op de server als base64

### Code constinstency  
* Arrow-functions  
* Ternary operators when I can because they look great.   
* Never using loops like for() and forEach() and always using .map(), .filter() and .reduce().  
* Always using const and let never var, arrays and objects are always const since they can be mutated the right way.  
* Try not to use global variables  
* Try to always use true and false, never falsey or truey values.  
* 2 spaces/no tabs. ESLint always on strict.  
* “No” semicolons  
* camelCase variable names, filenames and functionnames  


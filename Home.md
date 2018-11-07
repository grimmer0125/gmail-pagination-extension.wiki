Welcome to the gmail-inbox-pagination-extension wiki!

Todo list / issues: 
1. ~document.querySelector('.Dj'); -> document.querySelectorAll('.Dj'); may solve delay-update problem <- no, it only sovles multi-tab issue (different tabs will have its own data) but delay-update problem still exists.~
2. ~[**tried but fail, seems not possible, only can put ui on the top of gmail content**] wait for ".dj" element exist, then put the UI next to that one, not the current top position.~  
    1. https://stackoverflow.com/questions/5525071/how-to-wait-until-an-element-exists
    2. https://stackoverflow.com/questions/16149431/make-function-wait-until-element-exists/16149679 
3. [issue] no way to do pagination in the latest multi-tab Gmail UI enabled. The only thing we can do is to detect this and make some alerts. 
4. a delicate handle for converting a string to number (3,555 to 3555)
5. ~add other labels support, besides `inbox`~ 
6. ~~icon~~
7. sometimes the span of "total" will hide when UI is too small, and we can get the total info. at this time since it is hard to tell this belong which label from the queried info.  
8. [issue] in search mode, no way to know all pages right away.
9. load material-font, https://material-ui.com/style/typography/
10. ~[advanced-search] handle this case, e.g. https://mail.google.com/mail/u/0/#advanced-search/~
11. test HTML Gmail mode
12. ~test sublabel~
13. add tooltip
14. sometimes the page zoom (e.g. 120%) will make gmail's html (1/25) disappear and the slider will not show correctly (no fetched info.)

~delay-update problem:
solution: monitoring url for currentpage and monitoring start-last-total (by MutationObserver) for totalpages, decoupling these two.~ 
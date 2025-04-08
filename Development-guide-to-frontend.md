

\
**1. Introduction to the Walkthrough** [[0:00](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=0)](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=0)

![generated-image-at-00:00:00](https://cdn.loom.com/sessions/picture-in-scripture/296378e1a0b84016a5d415451fc80f83-0.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjk2Mzc4ZTFhMGI4NDAxNmE1ZDQxNTQ1MWZjODBmODMtMC5qcGciLCJDb25kaXRpb24iOnsiRGF0ZUxlc3NUaGFuIjp7IkFXUzpFcG9jaFRpbWUiOjE3NDQyMDkwODZ9fX1dfQ__&Key-Pair-Id=KQOSYIR44AIC0&Signature=hpPT8kh%7ErNEZJ3YiBtkRv3ZuQUrY%7Eqo0ErBgwdM1kmKBq0PjYcqZTVJ3L-nRoJj8C8H70VRUe77JJVJtGS2XAtNkES3%7E1yguiAhKynEXTHWhJcC5crNrGy9m2-B3zbgY-%7ER32uuKM97H1eJ%7ESMnpJPc-1I2s2GRicx39tvWXq4NXhZ7a-oyNNteSouTOO7fTXRnXQ45yjrLmzPYOnjxhrCyMARK1R2uXB1xaUv1BXB5GHsRDVvYPeoGFiOkoKSZMgtKhKN0viwhyUpjnEQipt%7EQ72skNpPZoHNebzD0xpc3SHWgfmxcrpT7kH5vLxqRG3SKGGtqyML50LDgWvC1Now__)

- Welcome to the walkthrough overview of the SendSuite front-end package.
- Purpose: To explore the front-end package and understand its structure and functionality.

\
**2. Prerequisites** [[0:16](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=16)](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=16)

![generated-image-at-00:00:16](https://cdn.loom.com/sessions/picture-in-scripture/296378e1a0b84016a5d415451fc80f83-16.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjk2Mzc4ZTFhMGI4NDAxNmE1ZDQxNTQ1MWZjODBmODMtMTYuanBnIiwiQ29uZGl0aW9uIjp7IkRhdGVMZXNzVGhhbiI6eyJBV1M6RXBvY2hUaW1lIjoxNzQ0MjA5MDg2fX19XX0_&Key-Pair-Id=KQOSYIR44AIC0&Signature=cjSu63EYDO27cIDg6Ic8Dwgpz7VOI9A5rxx7-lnl%7EpGpr6GaBDH%7EOPBQKZHt3uJWtWpdm%7EyYHBESe894NjS0sd60fnVtdX%7EJ0ib0BEYWBDOrzCmRCvu0MoYk70XbeT9sPKQd7tLW8kOzlRPhEzHlKjyr%7EO17Jw0LY0u%7E5pKqib9r3IUvWuUWRK6M45Zy2MGN8Jk9HDd-VvrDMfmJa2ZQ8nMSmdY%7Erl%7EkKnN8P8mtxG-afOy%7EASA8w78kkAEGs%7EId4w3E0xfSXv%7EyM7ZAl2%7EHJc795dpSHNyqgyJNxh2vYutnWzJNVIC7NYp4awbjtxGD3zPYucXT2xMm9g143gBhkw__)

- Ensure you have completed the getting started guide available in the README.
- Confirm that your project is running locally on localhost.

\
**3. Directory Structure Overview** [[1:19](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=79)](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=79)

![generated-image-at-00:01:19](https://cdn.loom.com/sessions/picture-in-scripture/296378e1a0b84016a5d415451fc80f83-79.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjk2Mzc4ZTFhMGI4NDAxNmE1ZDQxNTQ1MWZjODBmODMtNzkuanBnIiwiQ29uZGl0aW9uIjp7IkRhdGVMZXNzVGhhbiI6eyJBV1M6RXBvY2hUaW1lIjoxNzQ0MjA5MDg2fX19XX0_&Key-Pair-Id=KQOSYIR44AIC0&Signature=FBNk8zWn%7ECfzTny1uBc84haN8O6CydwOS6U854H1m9rCzY9Ts9Dn7B54SrWCPZJzMwQBpwWzxu9Sr6le4aro19P3kDny9ysecdYDGd72ILvYg3D5lp64LLBrosJgRY0MqcLZNrC48pnO0ytUZl7ajF8RpHvP056Ts74BoVKU8W49yH1vrzgcDL5EHsORoiph-VvNm07yg6c0ZKiNsWMnFyM5o1brsaIWG8KOXb9w2sfKnn08r0RPCYOMk%7E7NvGW4Ulear32Z1QmcgtOYtRoGnUI9P3lFQqo2EjcZs216Psxd7h1luafKp3v7fO3vFz338lbem8NGnWGyTyHvKS-NXg__)

- Navigate to the directory: `packages/send/frontend`.
- Understand that 'send frontend' refers to the frontend folder.

\
**4. Applications Overview** [[2:12](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=132)](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=132)

![generated-image-at-00:02:12](https://cdn.loom.com/sessions/picture-in-scripture/296378e1a0b84016a5d415451fc80f83-132.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjk2Mzc4ZTFhMGI4NDAxNmE1ZDQxNTQ1MWZjODBmODMtMTMyLmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwOTA4Nn19fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=XJtFjPdJD2q2gJKBUDfCR7Deol8eBHrdD8ciCIhiVxzLn%7EcRKZGfgNgY-B6qBKpUlScaq%7EySTkxm4Gv6ecMxTezM02Mw3BpEGv5kCzMYyyaNuOlryeFpJqTuO4IpGGnadkZ1%7EFR-5UipY24sZ16-yUEblSoKyNkALsCVePOStOXOqgpwcF%7EpuEcYH1np8R5UWHS90kCK684uKENiAF1qGhHI8Hku-SAeUZnibYbEnwDeBfXklnqFqtOG01vpAU2IeZWv5nk7VYuYzcCHoDEQGKbxmPeYGoCnd%7EnMhcLHiMWmxlnfhRXEtMC%7EvgWpTXGi8wORxWM22VbygUCI8aq-RQ__)

- The root of all applications is located in `source/apps/send`.
- Applications are built using Vue.js, which is the frontend library used.

\
**5. Types of Applications** [[2:24](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=144)](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=144)

![generated-image-at-00:02:24](https://cdn.loom.com/sessions/picture-in-scripture/296378e1a0b84016a5d415451fc80f83-144.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjk2Mzc4ZTFhMGI4NDAxNmE1ZDQxNTQ1MWZjODBmODMtMTQ0LmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwOTA4N319fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=j7VKKi3vQDMuq1GXoe%7EX90N5MPKoE3j1E8HBbe6C38Xh8Fpf0Yu%7EvUvoX6LAfyKTJx4ARVwKZqVta3kDV2moESWDsYc5-25tx7b1tDJRFvImAPiF-ASBhbZhF7GDH2fCJa6LAoSEqUwIaEmS0-mQc4BXf03mj8ZALRPHg2UIR-ym82r7vF8HzBJTUpVBMu2HislsXMuWz-zO1spbzFuNP2kRN0BSVpcbxpiyt-ATxQaF5-PL55oLsA-iunSYLHYeDgdnZMoaTHIs1WUrWtylNAVDCht6ViHnZ15IB4sheBqeD1AJzKpANcQnHVOk5KHaOmx9Wo4XtZ0EExqS1vZw2A__)

- There are three main files: `extension`, `management`, and `send`.
- `send` is the web client, while `extension` and `management` are add-ons for Thunderbird.

\
**6. Accessing the Web Client** [[3:34](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=214)](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=214)

![generated-image-at-00:03:34](https://cdn.loom.com/sessions/picture-in-scripture/296378e1a0b84016a5d415451fc80f83-214.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjk2Mzc4ZTFhMGI4NDAxNmE1ZDQxNTQ1MWZjODBmODMtMjE0LmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwOTA4N319fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=BWst8JJzwE1BKDnjKRb6w3GVVURXKq7672GPdGP3i3Mi%7Ety7-o81MyJyVe4A-RIZTmqemcbRJx8UG4mB4sCPM3FcianJHIPtTjgJ2iMVGmpUYgrOsL8qUwF5t-ibmyIEsRWTAxlCGmRrC90PjSUrcwqI0sHElXgIfa2vwgq0uMfjK2r0AxqzuUEcAOA-EordBpj%7ExFn%7E7%7EzvLeJVE2UcjosRDM3k3RtwiFX00zKI7IIXudjP%7ExTNq8WedGBR8ql%7E4kAKVk4gcqK0bdjLbquTBiLDHXVYA-PNhnW4x-e1MNm%7EhbRY-cnXnEJ-1-3bRSOpHq0vRuxYhdLgadLs4elG5w__)

- To view the web client, access it through your browser.
- The web client is easier to start with compared to Thunderbird add-ons.

\
**7. Understanding the Send File** [[4:10](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=250)](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=250)

![generated-image-at-00:04:10](https://cdn.loom.com/sessions/picture-in-scripture/296378e1a0b84016a5d415451fc80f83-250.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjk2Mzc4ZTFhMGI4NDAxNmE1ZDQxNTQ1MWZjODBmODMtMjUwLmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwOTA4N319fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=C3K1RNb0bMzLNKYdpvlQz5kDj4VDsVdoBU8selhbAQpHZmULKMXr05rAM1ehP3p7MOuremA49tJQK5sbA3TfLKs8RdBnXRADPB8pMwjs9Vvvzn7V7Go4fNM2n5UFVSBT61NhwyiX6o%7Ejcz5RyUVWUF%7EnB-cOnWXKjK66c6R6clVX7ytMpW0KcVxzFkAKSj%7EPv%7EWFsFGb0zOT8rc5aIwB%7ELyGpLSZyRJzxFCtbJSuY756TD6SxkhFIB3%7EyqoL8h9pdlis%7EL620GeH220mlmHEI9y8onJxx6rIMXkGg1jloqrGclJ%7EptyDYGRXRf8Fq%7Eo-ymIOVmBsHrerG6gGCNI%7EAg__)

- The `send` file simplifies the app creation process.
- It sets up the router and mounts the Vue application for the web client.

\
**8. Router and Routes** [[5:03](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=303)](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=303)

![generated-image-at-00:05:03](https://cdn.loom.com/sessions/picture-in-scripture/296378e1a0b84016a5d415451fc80f83-303.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjk2Mzc4ZTFhMGI4NDAxNmE1ZDQxNTQ1MWZjODBmODMtMzAzLmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwOTA4N319fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=b2F%7E-I3UVGSBHhQJ6AOBocFT-0yGYvvqB%7EA%7EaTxvwzKenFe9bkf-IOsCdvjYyRQ32qJm2Pq5ABQ2hC70u3Vv-C3701GJAXzyQOdRLgbFpExTzhrGcNEyjoXu%7EsSavKKOxuUYhwaOxK%7EbsSxMqsYYP6jGbSjl-8jvApNC4u2EZjlJRYj7H2xEIhohN938-96zCO-m1MlItcMnRzZWEcofkNwzSaPjI6hnI67hvsUfsLym8-lMcnbSTDFDIUdiCJJIXBkPydGzfCLwtcnrcqnmrWXxArivyt3xoheykYI93CiGDi5HE7p20kQi38rbRkct5fr4yrZnfLFybTcIbm45mA__)

- The application uses a router to manage different paths like `/send/login`, `/send/profile`, etc.
- The router view is responsible for rendering the content based on the current route.

\
**9. Inspecting the Page** [[6:00](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=360)](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=360)

![generated-image-at-00:06:00](https://cdn.loom.com/sessions/picture-in-scripture/296378e1a0b84016a5d415451fc80f83-360.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjk2Mzc4ZTFhMGI4NDAxNmE1ZDQxNTQ1MWZjODBmODMtMzYwLmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwOTA4N319fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=lD1TpDBcL7FhP9KB0LBREFhzwR9h7NNLWwYhVtL9YLE0IaXZjyKgFrrPIN9CvkzpZXCbbZNACOKzrv95x68ECHtfeHzGScztJiGJzNH8rPRE3j-ByNjVakjT8fsYxiUn4YjwhxpVG2rwI-Dp8z5K%7EInBkqQ0hOHBrrbtZycHu8qdXhUdNywIGXNB481WjOKwpuSP8SPVGhL3e%7EUMl6SiBr66AO-3zqzJf23MVviI1GiT5sQtpsJwoh7tM7unhG9SEnjwnQgDhIfr9fTt7M1He0DjVY2B91JpZA-AI6PPDmdXlrHjdCfBVXOD9kx4Aw6UWsCXwgPlsCyIgn%7E%7EcHB8Xg__)

- When accessing the path `/send`, you can inspect the HTML structure.
- Changes made in the code will reflect immediately due to hot reload functionality.

\
**10. Using Vue.js DevTools** [[7:31](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=451)](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=451)

![generated-image-at-00:07:31](https://cdn.loom.com/sessions/picture-in-scripture/296378e1a0b84016a5d415451fc80f83-451.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjk2Mzc4ZTFhMGI4NDAxNmE1ZDQxNTQ1MWZjODBmODMtNDUxLmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwOTA4N319fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=V6S1Fv9olHB1SE9PkFeQ6mSy4aTlQhERwu6AjHu13cTHtiQuu3rw2HTq9hD22IJCCg6jgPdRSdVDD5H%7EzzP4wfoYGRRgNiaqvjy8mMrCYKZjIguWCogZvaJ05rCZqnATqR1tTI9NciE5%7EDFb8sN4GMCunAjCROgZbrLmywXPTh2-hx7oKUNiTUDW2rzg0OJLkbK7M7x8uuX2THIKvi7m4XGiJGUYFIBUm98A%7E-LxPsH7OkmYfACGfwqfrEmDeeQGfMfBFP6Lr23VBaOYlj9sDzyaBPPuDyXmFPvwgtMEiYF02MGj9nPivPRbLZNMdyYwP9LdLmxW5x6Hn-JMtIzHpQ__)

- Install Vue.js DevTools for better inspection of components.
- Use the DevTools to find and inspect components like `FeedbackBox`.

\
**11. Navigating Components** [[9:03](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=543)](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=543)

![generated-image-at-00:09:03](https://cdn.loom.com/sessions/picture-in-scripture/296378e1a0b84016a5d415451fc80f83-543.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjk2Mzc4ZTFhMGI4NDAxNmE1ZDQxNTQ1MWZjODBmODMtNTQzLmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwOTA4OH19fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=bTX4U50f0-1SeLYJ9mjeS4cVIxEfiDTOMe1TDdG9szkNuCw9xq3LLrIlzG-OIhpeFZEcFNluLqFuXjEKl80xV%7EYXpQtlAevfR9UfsjF7OC0q0VFEdmdnro3Q42N5R4eOMHkeIg2qa2jfQYrhP0lyQfNdTObpo02a-XD1myF2rtF3so8qGNZ3C8v8vxsWTtFvDmckWKB0J%7EDuRJYVc5JFWjeaQFKCpxmQzdmZ17WcQFohkF4i6DpPivixs2rGuGEnEvKMN-XsIkvg6tP5r-4288AakF8uV4UMpQJqBho2%7ELkUnaDXis7rvnnRyfEX%7EKNsvh%7EirVg68AlDgGhmWE9gAg__)

- Learn how to navigate through components using the DevTools.
- Understand the relationship between components like `HomeView` and `FeedbackBox`.

\
**12. Making Changes** [[10:34](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=634)](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=634)

![generated-image-at-00:10:34](https://cdn.loom.com/sessions/picture-in-scripture/296378e1a0b84016a5d415451fc80f83-634.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjk2Mzc4ZTFhMGI4NDAxNmE1ZDQxNTQ1MWZjODBmODMtNjM0LmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwOTA4OH19fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=c3o8E6rvsAIWM5BnvYUVGnP4z4xL9hn3vSCMc3m4JydDR-S6gef3ajq2uSjFPQuwXuG95e6CV78Q9vZ7z-QrjMTpoOM8RG8ZwLLJXYWtn464u73VPgXXSoHOxsUqPVo6SRt597sZozAs6tpINOUCNKjtE5%7EcKeE4iTu2s83moFVsFyypu6mAvDmhN1Vmd0Iobwsu1LhHEqowKQGDHHhlmaoKVd8gVPW0mnPk59jjoNuKlTgeKxk6gg-JrVlFG6-balBbltTi3p4ONaMFv7rJDqCgMFfSCn2FnDb2eXDzlBX-aJQmhp7oNKHqwTueoN6%7E2Q-kLcOOmPWhNNU8FBIkhA__)

- Example: Modify the text size in the `FeedbackBox` component.
- Use Tailwind CSS classes to adjust styles.

\
**13. Submitting Changes** [[12:14](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=734)](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=734)

![generated-image-at-00:12:14](https://cdn.loom.com/sessions/picture-in-scripture/296378e1a0b84016a5d415451fc80f83-734.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjk2Mzc4ZTFhMGI4NDAxNmE1ZDQxNTQ1MWZjODBmODMtNzM0LmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwOTA4OH19fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=M4mBXcQW%7EdZK4m8EGXJfsKKP7pZEWCbPPaYJdsofO4jnXN7jcpeI8vMtMAJ6CRKERm2IO5q7uboLukJsyuH3h63VlS8YEs%7E1oUHJU826h1wCh87HRH0e8L1qQq96r8rSXaI-ykp9J0cxmQsvM8CGvuyOH7309wLaSK2huk1LaS4AfJp9RAAznotFacpSuKOcR%7EwWKZKe53eghB0R4BiDtM6-4-3vB4Zm2AwzhiEDLrTnXkD4uX01DYWi5rLoTYND-9fkDefVXvmvmJsFo-%7E7452dosCGGbSrmPte3iQUmEw3Id8D2V9JbhvhMYjgnjOMI834ghWRHvvI48z4zZ9mJg__)

- After making changes, check your modifications in source control.
- Create a branch and submit a PR for review.

\
**14. Conclusion and Support** [[12:36](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=756)](https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83?t=756)

![generated-image-at-00:12:36](https://cdn.loom.com/sessions/picture-in-scripture/296378e1a0b84016a5d415451fc80f83-756.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjk2Mzc4ZTFhMGI4NDAxNmE1ZDQxNTQ1MWZjODBmODMtNzU2LmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwOTA4OH19fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=SGQx82pHk88rI7KFufRMN6-9dkzqto6CenP0ok-cNWa%7EE5H8v0mwiWfpzDRZmi0lovh4CDGpk7KYAv4oJ2D3fyrRrfSEc2uV-whgSE8ZBhVvDnSTOK%7EYW3wcb4yAOl%7EI7m3gEgfluo8qk7aS4z1P8%7EwUj-Bx7AcrLmvzLizAIv1V8pdH-ZRwQWdZqKTQ5jVxkGvhz8qz-ufwbY-XkZ37c4zqKxaZj02Rpt-ramv-j0qO5Q6EyYO4akfvki0ZgJQvzyh5GcnnqShdXYuARAGvBdD20qM9y1yk2H3On7CvGAOjQC4iLo%7EsT34VHmtjsfakpX8w7S-FjoMY4qv%7EtbyfkA__)

- Recap of navigating the front-end folder and the web part of the application.
- For questions, refer to GitHub issues or submit a Google form.

### Video walkthrough

<https://www.loom.com/share/296378e1a0b84016a5d415451fc80f83>
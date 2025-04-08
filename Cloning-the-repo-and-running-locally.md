\
**1. Introduction to Thunderbird Send Setup** [[0:00](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=0)](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=0)

![generated-image-at-00:00:00](https://cdn.loom.com/sessions/picture-in-scripture/24bf5aacdddb4a119cc3b83e3e881f01-0.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjRiZjVhYWNkZGRiNGExMTljYzNiODNlM2U4ODFmMDEtMC5qcGciLCJDb25kaXRpb24iOnsiRGF0ZUxlc3NUaGFuIjp7IkFXUzpFcG9jaFRpbWUiOjE3NDQyMDcwNjh9fX1dfQ__&Key-Pair-Id=KQOSYIR44AIC0&Signature=R4AjKwdjCTQoHU%7E3FVoCIDabK1dmbWtU1T4tCuHqz189LfC9saIJhjTgghGAChgdZm%7Es8I2yEoU61AL4Sj6YUnPtC%7EDhOgjr7k1hJv8WMGGMPniZ5bbwP0q6EqF479DMVz3eMHSZLT5bXfUf9CaVj-I0pqkQjQ%7E9knoqGn807XW2AInQQ5TWi%7E-z5bH8CKtw1Y742vb-cMI8oIY-yloZX5oqsI-yP2SvaJhEZVLoWLFBgNudVWTkAv1ok%7EOwshPSdnt836WkhEcG%7Ea3o7Hu80lBi2rbnx22XN-Fppit2A5eJMQHE2OasAYpxLjga6l-DQnVFZg4uhX3eZPhvMRR2uw__)

- Welcome to the quick guide for setting up Thunderbird Send.
- The guide covers setting up both front-end and back-end environments locally.
- No special credentials or FXA required.

\
**2. Cloning the Repository** [[0:56](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=56)](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=56)

- Clone the repository using `git clone` and navigate into the project directory.
- Ensure you have the repository open in your development environment.

\
**3. Installing Required Tools** [[1:21](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=81)](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=81)

![generated-image-at-00:01:21](https://cdn.loom.com/sessions/picture-in-scripture/24bf5aacdddb4a119cc3b83e3e881f01-81.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjRiZjVhYWNkZGRiNGExMTljYzNiODNlM2U4ODFmMDEtODEuanBnIiwiQ29uZGl0aW9uIjp7IkRhdGVMZXNzVGhhbiI6eyJBV1M6RXBvY2hUaW1lIjoxNzQ0MjA3MDY4fX19XX0_&Key-Pair-Id=KQOSYIR44AIC0&Signature=mUa%7ETUKDm9H4VAZ8B%7EuwhKcTdHiaiZskduv8HNLIhTgYvRSl3GaUJ1N8RbsM7gd%7EtnzOEkFjF1zTKL%7EQnTpifeHsBy0fH5GSNOzOKhAqRGe4CkkgRN4V%7E%7EwcrZUItrArdr0M4neShhCTTqCMN3f5bqVF2fXLO%7E2bDE0PKEVBMTPTuwYRfqgJ6phFuF9WOUdPK2li4A4QQNMAc3cu%7Ed6nEpengDIsYVj1B2mjVMGTQKBkTM2MJH%7EsS%7EDPoH3sqrfnxD7oaCXGl4F1HVVfz5UtnS8ZLjiZb2jnr2JxhDzuu9fq3SKehkwTh0TR8j40DY75nCZcHDuRq01ymd-Ywidgrw__)

- Install `pmpm` and `bun`, tools necessary for building the project.

\
**4. Setting Up Environment Variables** [[1:35](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=95)](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=95)

![generated-image-at-00:01:35](https://cdn.loom.com/sessions/picture-in-scripture/24bf5aacdddb4a119cc3b83e3e881f01-95.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjRiZjVhYWNkZGRiNGExMTljYzNiODNlM2U4ODFmMDEtOTUuanBnIiwiQ29uZGl0aW9uIjp7IkRhdGVMZXNzVGhhbiI6eyJBV1M6RXBvY2hUaW1lIjoxNzQ0MjA3MDY4fX19XX0_&Key-Pair-Id=KQOSYIR44AIC0&Signature=FPZwmxuMPv6fgaAbXXjffRXVCZKUD4ALeMTz1hijO-bEgpBD%7EsHOWgOC8yb8wH2xxu%7E9G4Ik9NJkiG2ck%7ERlXve%7EZf%7ENfjDYEbvsyHR3gnJz9B4VMN7v4vUUJmWS3Y129BtjyVEEWe3gx82hYz4eSKY4WZLjaC0ffLyxSCqFEMhAT%7E-7K9l%7EjUP93fISdzPRoQC-vNq8PgEUJIklsMcnd5vBdhThZj4j4ek0SGVcYp6P2yPNfpu46zElKysFrgxkFlJvVjYf4uVJTNiARurt1juYqj9SFltwualx0Hwo9rSEEuhhTrPhJyrQOudbjvByKL8DQIYmWYV9fQdIjx2SWw__)

- Open the project in VSCode and set up the `.env` file.
- Use the command `learn.run setup-local` to copy necessary keys into your project.

\
**5. Installing Dependencies** [[2:43](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=163)](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=163)

![generated-image-at-00:02:43](https://cdn.loom.com/sessions/picture-in-scripture/24bf5aacdddb4a119cc3b83e3e881f01-163.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjRiZjVhYWNkZGRiNGExMTljYzNiODNlM2U4ODFmMDEtMTYzLmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwNzA2OH19fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=JohT403dwOrZBdUzkeuHwsMzfWooSAeeZZJdjKCd7MYozh-Z6ZMPeGLr4U9WDzRE%7EArnLGCjNuHcLfJRAOZOzyZZV2ZKm04J%7EACyT%7EtdVLXnLmB2JmpJX5uLO2%7Edu2dDLrPqVDegrcNWKQ4zfyBQXFEF5mAHXBwevf%7ELoElq%7E2G5Lj5pY6N69T4lqD8R4pTaUMOOGQBfrf%7EXwHsahoZ5ly2EctySH1Y8XCA0y6CK6kPziHzG6NBqH9i3ft4jawBvZjiyrAFuYeWlKVroCpHBSPGZyYRqFy2Fdk-32N5bepWDTNckHKLrqgAfEemoEhOL4Yl5W2AwMubdwL5oB1hBjQ__)

- Open a new terminal, ensure you're in the root directory, and run `pmpm install` to install all dependencies.

\
**6. Running the Application** [[3:27](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=207)](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=207)

![generated-image-at-00:03:27](https://cdn.loom.com/sessions/picture-in-scripture/24bf5aacdddb4a119cc3b83e3e881f01-207.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjRiZjVhYWNkZGRiNGExMTljYzNiODNlM2U4ODFmMDEtMjA3LmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwNzA2OX19fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=nrNUcj4VjfVYqk8srPQFQKOlYX5b1BzndrYkeRhNu31sfb27Pu0xNUWDftFGp7ZQEKlOS6L2TyCfFbbiZnr0jMVLxtO5seivO1uYfw2jSgiu4FcgnNpLLVulasVt%7EuZmPm70BKPyDy18NBx36pBT%7E06cOTcVJxsc0XMUCxlec%7EfXJA3BHL213a0mqcDPZ736eTtWQ-3daRX-k5PbKheNY5JTVbbjRcXZZ28J42gk7Bh3FdA8ZMGZRI3ogB9IKp1BITrZm9qTDUJNhA9ys-QM3j0TRs6xf5dF9A1qUExM3vW%7Es74WyVW7EjQJuDGb9dkPl15TfRz30QdgSf6aP2iClA__)

- Run the command `lerna run dev --scope send suite` to start the front-end, back-end, database, and proxy host.

\
**7. Verifying Application is Running** [[4:48](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=288)](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=288)

- Check that the server is ready at port 8080.
- Access the application at `localhost:8088` and ensure you see 'Echo'.

\
**8. Accessing the Front-End** [[6:24](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=384)](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=384)

- Open `localhost:5173` to access the login screen for local development.

\
**9. Registering a New Account** [[6:49](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=409)](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=409)

![generated-image-at-00:06:49](https://cdn.loom.com/sessions/picture-in-scripture/24bf5aacdddb4a119cc3b83e3e881f01-409.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjRiZjVhYWNkZGRiNGExMTljYzNiODNlM2U4ODFmMDEtNDA5LmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwNzA2OX19fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=joU8DbYowYcqkR%7EA%7EhpxXVcLXD4%7EVjEzbHxGDSOWi2%7EvsH0f3LyGpMLQDyhTcQtkBu7rPoyOJbLp%7EQFEtOdQlP49oWzJPwUQjBhlzEA2u7CcDZB%7ErQELbo4V0Vlmnkto6%7EncOak35tRTn22uxAaeLLfinrRto7QMvDwQAAcnro2x2kIDN0kE5g8bmdKOaF3wxT-RdgGYXGWTGJLB9snDmZf-TW1MnDBuJtPzCzO2tvk34y5%7Ed95Jj1Liyou7EJLTBFyWkN-ycdy4pm5sjbW9dKBlNXJVIJ-lw4JqakY48lZvNlfe6RFetPzWrZGUVdCDDQGLx8x32jOkN0HutiyMOw__)

- Register a new account using a test email and password.

\
**10. Encrypting and Backing Up Keys** [[7:43](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=463)](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=463)

![generated-image-at-00:07:43](https://cdn.loom.com/sessions/picture-in-scripture/24bf5aacdddb4a119cc3b83e3e881f01-463.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjRiZjVhYWNkZGRiNGExMTljYzNiODNlM2U4ODFmMDEtNDYzLmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwNzA2OX19fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=i0nGzb7NtJl24RcNQJgQ48f0Ah0g4MJfxOF%7E0wjkT-cGREqfQBC5KLawhR0CP4%7EHfb4L8pOeDMkVnZvYmIEBdwqdWppN5W6TD%7ERqtFbJrEpYU7ke0AzBj9lemAzL0b9enn9DNc-xDouiAJJ9%7EUKF00tO15XvW6gEy%7EZUIGwNv0pNTxjRwEYZXoXLvKzZCp6KNN8fOhLR3SRJzp0OZSUVO0yOCU6n6p9mPqoDUcyL9z%7E7YUZ%7E%7EVMyT0bg1L2B-N0CFV-BKnAulMCkMwQPJnvFzl1w9Z-jzNBK%7ELRWRRhr2sj6GHnPX1RHHINlEm6pIQ4xvHpuCykazub%7E2Wjxoqks2g__)

- After registration, encrypt and back up your keys by generating a passphrase and downloading the file.

\
**11. Uploading and Downloading Files** [[8:25](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=505)](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=505)

![generated-image-at-00:08:25](https://cdn.loom.com/sessions/picture-in-scripture/24bf5aacdddb4a119cc3b83e3e881f01-505.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjRiZjVhYWNkZGRiNGExMTljYzNiODNlM2U4ODFmMDEtNTA1LmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwNzA3MH19fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=ASP%7EoWgcqo8hkKmmGoBBaMJWxRm2s9WsKxLjG4QbaXHaDd-rsnjzeuTMFhbI7lgmxKOlWtblKFUTuJJ5hvDW9E-5bZkPLs5O4jiq-cSpU21pibEJQvIGSrsxdSJbZW9L8N66fK5vmt%7E15xpiTfLM-mRcM2V8eIeXT2O1bB7bOQq%7EvzHkuPAKKLDEWBDpiMeZzyJl-zumlFNoViuDfuN2Fx-D31FUJLIUnBCChc5HmFBOwdCpWmRFOYSkFezKmRxiMY05%7EwnnFXyfDT0jLonJ7mjk2uP1trKMe3SK6jJ5SIVHAI06%7E7GeiLml2XtXwfAUYCxQ3BoX4OYYVEwPCecBhQ__)

- Test the application by uploading and downloading files.

\
**12. Checking Running Containers** [[8:55](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=535)](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=535)

![generated-image-at-00:08:55](https://cdn.loom.com/sessions/picture-in-scripture/24bf5aacdddb4a119cc3b83e3e881f01-535.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjRiZjVhYWNkZGRiNGExMTljYzNiODNlM2U4ODFmMDEtNTM1LmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwNzA3MH19fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=oev%7E9zSvOkQI4OZKW5MSmDbT0jPq2-%7E4Zg52OI5ZILwmXSRW8RdisxYAXSJagmUIeIX0uW5043Pj36RvhA4ptDa7SaFXyo-oQusw24WVo78Ra7396LakDbLCHkdExhCQn3a2IS-%7EB-Ux%7EiWmPQm83akgmi0Xvfvs52vH-TtWi7YLeHq7fIWG5kZ6rOIvUBclfRsn9zdVO4cDeS2YYRQ0jZGu7fzQBDYCBtOCp49yw56Z9swTRcGH-Hof04xn8GS-JGnmL3drdm9kfgVFAXE8H3tIw4F00DVr6MnB0YxtMRS8O4whKqLDUV-iS8b-cSorOMX3fiSze-zIFzyqxBLPyQ__)

- Verify that all containers (front-end, back-end, database, reverse proxy) are running.

\
**13. Understanding Project Structure** [[9:19](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=559)](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=559)

![generated-image-at-00:09:19](https://cdn.loom.com/sessions/picture-in-scripture/24bf5aacdddb4a119cc3b83e3e881f01-559.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjRiZjVhYWNkZGRiNGExMTljYzNiODNlM2U4ODFmMDEtNTU5LmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwNzA3MH19fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=f2XtuWtMa5M1nGoWx499QEdhg7FOpnN3mf5-5RRP8vLMMZ8mZ8VM7qwzfCAIzdfKCbByKVvlQs-35mtCwNe1ufpNb%7EyRbCuHb6BVg-L6JjLA1EiGtRZbRaxE-i7-7iQb0vmCVwJOXdTCK1oxln41kfCtZ5pkrdRni5BY84ySeoklDtFUZFu1t1DMeFp2R6u4LOTUIoAMK%7EYupTQvmvUAONM3TFIH2FGwmcsFehGl7kTSvYIeuIAeOIfcYrKufKRCY19Hdehe2idaitLq-WUqJsDz6vIucajkjzks3miFa86YqtbsckzQvYM6aZ5GZa0XrrX2ITXSAMepOICrnJEpXg__)

- Familiarize yourself with the project structure and available commands in the `package.json`.

\
**14. Running Commands from Different Packages** [[12:32](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=752)](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=752)

![generated-image-at-00:12:32](https://cdn.loom.com/sessions/picture-in-scripture/24bf5aacdddb4a119cc3b83e3e881f01-752.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjRiZjVhYWNkZGRiNGExMTljYzNiODNlM2U4ODFmMDEtNzUyLmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwNzA3MH19fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=dWZe0PVC2K9XloFDvXcPuie%7EZt4Cfpu9Wei2ui7jDF2H7YeSWjDo0rHnzNYOFcvouUTBmmmB5zb0-nfj7vTjm%7EosZSuLBA-j14hkLvw3F0LMZ9TIp51kBJZvE6am5G2FAVJoOecDyLRe3mE6V0NFHYuHaLJSFol8fX-1iiqhVpv14eaZ3UrOuRCJix8BgE8OYCYPTKBMMBYCsfr0TgPxPH80GQx6VHQwRUQ34RbCSfq4FOW4gcFJiexpaAC69oqvfE3HylFOguy4dpBYMkmpAieKoG90zcz-YqL0VSKzlHgTfSfhHpfyLvYIWH5px5TlqoqR9yyr0ETSdCr%7EVOJrJA__)

- Learn how to run commands from the root or specific package directories using `lerna`.

\
**15. Conclusion and Final Checks** [[14:08](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=848)](https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01?t=848)

![generated-image-at-00:14:08](https://cdn.loom.com/sessions/picture-in-scripture/24bf5aacdddb4a119cc3b83e3e881f01-848.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jZG4ubG9vbS5jb20vc2Vzc2lvbnMvcGljdHVyZS1pbi1zY3JpcHR1cmUvMjRiZjVhYWNkZGRiNGExMTljYzNiODNlM2U4ODFmMDEtODQ4LmpwZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc0NDIwNzA3MH19fV19&Key-Pair-Id=KQOSYIR44AIC0&Signature=guAeSbotffYcgnDTlkZqo42qtcYuZdzzPyN3Z6aN90R9dZ3u9CpvdwAW5qKWkY-oF3F3v1-H8bLT4Zm81WPTxhtLNwslDxfTdvmDl0fV8TGJQ1VJnwpzm1WeKxypPdH4X6gHgeiIUYsIU0eBH36vYH-EdVCOTVxvHxXLibc0CmXRtRZcVM%7EtIzmFtkOiUpZ74c2%7Exz9oGJpsHC-fPkb0%7E-C-K70ClbM6sgICf3M4ts30nNb6h8DriA53JA-NOf-Xfc252Y0C8YvB572VtZCV1D87g5sob0205OfKuAHiGOKO7Rig%7EA9GY-z8r2xzpK9bPq8z%7EAZSMF1LYQSyMHIIlw__)

- Ensure all components are running smoothly and thank you for following the guide.

### Video walkthrough

<https://www.loom.com/share/24bf5aacdddb4a119cc3b83e3e881f01>
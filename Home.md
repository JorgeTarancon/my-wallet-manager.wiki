Welcome to the my-wallet-manager wiki!

Next steps:
- Create orchestration (Github Actions) to retrain model
- Create connection to Yahoo finance to download data from stocks and insert into Google Sheets (streamlit_ui will write a stock (JSON) in a file inside a docker volume. Listener_endpoint will reading from that file and ask through Yahoo finance API information about the stock and return a response writing it on a different folder of the volume).

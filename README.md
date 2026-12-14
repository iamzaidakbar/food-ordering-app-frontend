# Food ordering · React frontend

Browse nearby shops, add items to a cart, check out and track an order. Shop owners can update their storefront and menu in the same React application.

[Backend repository](https://github.com/iamzaidakbar/food-ordering-app-backend) · [App entry point](src/App.jsx) · [State management](src/redux)

## Follow an order through the UI

| Step | Where to look | What happens |
| --- | --- | --- |
| Discover | [Data hooks](src/hooks) | The client fetches shops and items for the selected city. |
| Purchase | [Cart](src/pages/CartPage.jsx) and [checkout](src/pages/CheckOut.jsx) | The customer reviews the basket and submits the order. |
| Track | [Order tracking](src/pages/TrackOrderPage.jsx) | The tracking view works with the location updates sent through Socket.IO. |

## Local development

Start the backend on port **8000**. Its default port is 5000, but the client uses `http://localhost:8000` in [App.jsx](src/App.jsx).

```sh
npm install
npm run dev -- --port 5173 --strictPort
```

Open http://localhost:5173. The API and Socket.IO server both expect this origin. If Vite selects another port, update the allowed origins in the backend before testing.

Run `npm run lint` for ESLint and `npm run build` for a production bundle.

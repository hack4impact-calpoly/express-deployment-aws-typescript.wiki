## Repository structure modifications
All backend-related files should live in the `backend/` directory, with your main server file being titled `server.ts`.

## Express specific
The stateless nature of deploying on Lambda requires that Express apps are exported instead of listening. 

### Removing `app.listen` from production
Listening can be made a dev-only process by moving the `app.listen()` statement into an `if` statement as follows:

```js
if (process.argv.includes("--dev")) {
  const PORT = process.env.PORT || 4000;
  app.listen(PORT, () => console.log(`server running on port ${PORT}`));
}
```

To now run this app in dev-mode, make sure your "starting" command includes the `--dev` flag. Ex: `nodemon ts-node server.ts --dev`.

### Exporting the Express `app`
At the bottom of your `server.ts`, export your Express app using `export default app;`.
# TODO - Fix "Please select Main Hospital" login error

## Steps
- [x] Investigate login flow (view, controller, repository, stored procedure)
- [x] Remove obsolete "Please select Main Hospital" validation in `UserController.LoginClick`
- [x] Build/verify the project compiles (compile succeeded; only DLL file-lock errors because IIS Express is running)

## Notes for manual verification
- Restart the app in Visual Studio (stop IIS Express and re-run) so the new DLL is loaded.
- Log in with a non-SuperAdmin user. It should now go straight to the dashboard without the "Please select Main Hospital" error, since the `LoginUser` stored procedure auto-selects the hospital from the user's own record.

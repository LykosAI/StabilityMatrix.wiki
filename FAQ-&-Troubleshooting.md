# FAQ

## 1. Can I move Stability Matrix to another drive or computer?
- Yes, the Data Directory in both Portable mode and selected directory mode is able to be moved to another computer.
  - In portable mode, simply move the "Data" folder along with the app (keeping them in the same destination directory). 
  - In selected directory mode, move the app and the Data Directory separately. When you start the app for the first time after moving, it will prompt you to select a Data Directory again - select the destination where you moved the new Data Directory and it will be recognized.
> The Data Directory holds platform-specific assets and should not be moved to another Operating System type (i.e. Windows -> Linux)

# Troubleshooting

## 1. The app starts but is not visible / appears to be off-screen
> We've added more checks from v2.1.0 onwards, but this sometimes happened in multi-monitor setups when the last saved window position is out of 
bounds. 

To fix this start the app once with the launch argument `--reset-window-position`
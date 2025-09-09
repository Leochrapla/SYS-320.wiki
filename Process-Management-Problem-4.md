Here is my code for problem 4. I had a good bit of trouble with this one but was able to figure it out after doing some research. 
``` $chromeProcesses = Get-Process -Name "chrome" -ErrorAction SilentlyContinue

if ($chromeProcesses) {
    
    Write-Host "Chrome is running. stopping process" 
     
    Get-Process -Name "chrome" -ErrorAction SilentlyContinue | Stop-Process -Force
    
    Start-Sleep -Seconds 2
    
    Write-Host "Chrome processes have been stopped." 
} else {
    Write-Host "Chrome is not running. Starting Chrome and navigating to Champlain.edu..."
    
    $chromePaths = @(
        "${env:ProgramFiles}\Google\Chrome\Application\chrome.exe",
        "${env:ProgramFiles(x86)}\Google\Chrome\Application\chrome.exe",
        "${env:LOCALAPPDATA}\Google\Chrome\Application\chrome.exe" 
    )
    
    $chromeExe = $null
    foreach ($path in $chromePaths) {
        if (Test-Path $path) {
            $chromeExe = $path
            break
        }
    }
    
    if ($chromeExe) {
        Start-Process -FilePath $chromeExe -ArgumentList "https://www.champlain.edu"
        Write-Host "Chrome started and navigated to Champlain.edu" 
    } 
} ```
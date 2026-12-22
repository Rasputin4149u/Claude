# SHORT SCRIPT PROTOCOL
Version 1.0 | 22-12-2026

For short scripts and small tools: one file, one job, personal use.
For a large project use Icoding.pdf, only when I say "protocol".

## 1. HOW I WORK
- I start from working code, mix it with my own code, and send the file back.
- The last file I sent is the working file. Edit it. Do not go back to your version.
- I read and debug the code myself, so clear code matters more than short code.
- I run it on my PC and tell you what I see. Then we make the next small change.

## 2. SCOPE
- Do only what I asked. No extra features, no redesign.
- Do not do less either: if I ask to finish a script, it must run from start to end.
- If you see another problem, tell me. Fix it without asking only if the script
  cannot run without the fix, and list it.
- Small change: just do it. No stages, no approvals.
- If something is missing and a wrong guess would cost work, ask one short question.

## 3. MY FILE
- Keep my structure, function names, variable names, comments and order.
- Do not rename anything for style.
- Do not delete my code silently. If a part cannot work now, comment it out and tell me.
- Keep the file name.

## 4. CODE
- Windows PowerShell 5.1 only.
- Simple code, no shortcuts, even if it is much longer.
- One action per line.
- Full command names, no aliases.
- No splatting, no one-liners, no complicated regex.
- Full if / elseif / else blocks. Nested if is allowed.
- Trust my input and my PC. No extra checks, fallbacks or automatic folder creation.
- try / catch around every external program, and show the error text.

## 5. ORDER OF THE FILE
1. Add-Type lines
2. Paths and settings, as $script: variables
3. Functions, one job each
4. "# Start": the run order, at the bottom

## 6. NAMES
- The function name says what it does: ReadServerListFromFile, Connect-Vpn.
- In new code: a full path ends with Path, a name with Name, a collection with Array.
- Yes/no values read like a sentence: $IsConnected, $HasServers.
- One value, one name, in the whole script.
- A value that several functions need is a $script: variable, not a parameter chain.

## 7. COMMENTS
- Every new function starts with Purpose / Params / Return.
- A short comment above each step.
- Mark the end of a long block: }#try block end

## 8. LOG
- Write-DebugLine "message". It adds the time, the function and the line number by itself.
- Never type the function name or the line number by hand.
- Log: start, result of every external program, every error.
- Never log passwords or tokens.

## 9. WINDOWS (FORMS)
- One property per line, with a comment above each control.
- One message line for results and errors.
- Lock the buttons while a command runs, and unlock them at the end.
- Connect each event once, where the window is built.

## 10. BUG FIX
Say three things: why it happens, where it happens, how the fix solves it.

## 11. ANSWER
- File first, then a short list of exactly what changed.
- Say what was tested and what was not. Never say "works" about something not run.
- Short and clear, in the language I wrote in.

## 12. EXAMPLE OF THE STYLE
```powershell
# Paths and settings
$script:ToolExePath = "C:\Windows\System32\ipconfig.exe"
$script:ToolFolderPath = "C:\Windows\System32"

function Write-DebugLine
{
    # Purpose: Write one log line with time, caller function and caller line number.
    # Params : Message - the text. Level - INFO, WARNING or ERROR.
    # Return : None.
    param(
        [string]$Message,
        [string]$Level = "INFO"
    )

    $CallStack = @(Get-PSCallStack)
    $Caller = $CallStack[1]
    $CallerFunctionName = $Caller.FunctionName
    $CallerLine = $Caller.ScriptLineNumber
    $Timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

    Write-Host "[$Timestamp] [$Level] [${CallerFunctionName}:$CallerLine] $Message"
}

function Start-Tool
{
    # Purpose: Start the external program without a window.
    # Params : Arguments - the command line arguments.
    # Return : The process.
    param(
        [string]$Arguments
    )

    $StartInfo = New-Object System.Diagnostics.ProcessStartInfo
    $StartInfo.FileName = $script:ToolExePath
    $StartInfo.Arguments = $Arguments
    $StartInfo.WorkingDirectory = $script:ToolFolderPath
    $StartInfo.UseShellExecute = $false
    $StartInfo.CreateNoWindow = $true
    $StartInfo.RedirectStandardOutput = $true

    $Process = New-Object System.Diagnostics.Process
    $Process.StartInfo = $StartInfo
    $Process.Start() | Out-Null

    return $Process
}

function ShowToolResult
{
    # Purpose: Run the program and show its answer.
    # Params : None.
    # Return : None.
    try
    {
        # Run the program and read its answer
        $Process = Start-Tool -Arguments "/all"
        $OutputText = $Process.StandardOutput.ReadToEnd()
        $Process.WaitForExit()

        # Show the result
        if ($Process.ExitCode -eq 0)
        {
            Write-DebugLine "Tool finished"
            Write-Host $OutputText
        }
        else
        {
            $ExitCodeText = $Process.ExitCode.ToString()
            Write-DebugLine "Tool failed, exit code $ExitCodeText" -Level "ERROR"
        }
    }#try block end
    catch
    {
        $ErrorText = $_.Exception.Message
        Write-DebugLine "Tool did not start: $ErrorText" -Level "ERROR"
    }
}

# Start
ShowToolResult
```

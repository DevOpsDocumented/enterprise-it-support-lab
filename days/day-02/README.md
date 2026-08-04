# Day 2 - Understanding the Windows File System

**Date:** August 4, 2026  
**Role:** Junior Enterprise IT Support Analyst  
**Company:** Northstar Solutions  
**Status:** Completed

---

## Shift Summary

Today's focus was understanding how Windows organizes, stores, and identifies user files.

I learned how Windows user profiles connect users to their personal Desktop, Documents, Downloads, Pictures, and other folders. I also practiced reading file paths, identifying file types through extensions, navigating File Explorer, and using Command Prompt to locate a Windows user profile.

The support scenario focused on helping a user who could not locate an Excel spreadsheet saved the previous day.

---

## Ticket Worked

### INC-1002 - Missing Excel File

**User:** Michael Chen  
**Department:** Sales  
**Location:** Oakville Office  
**Priority:** Medium  
**Affected Layer:** User Data  
**Scenario Status:** Troubleshooting workflow completed

### Reported Issue

Michael reported that he saved an Excel spreadsheet the previous day but could no longer locate it. He required the document for an upcoming meeting.

### Symptom

The user was unable to locate the Excel file he believed he had saved.

### Root Cause

The exact root cause was not assumed during the training scenario. Possible causes considered included:

- The file was saved in a different folder.
- The file was stored under another Windows user profile.
- The file was saved to OneDrive or another cloud service.
- The file was saved to a connected USB device.
- The user did not remember the exact file name.
- The file appeared in Excel's Recent Files list.

### Investigation Plan

1. Confirm the name or partial name of the file.
2. Ask where the user believed the file was saved.
3. Verify which Windows user was signed in.
4. Check the user's Documents folder first.
5. Check Desktop and Downloads.
6. Review Excel's Recent Files list.
7. Check OneDrive or other cloud storage.
8. Ask whether a USB device was connected when the file was saved.
9. Use Windows Search if the likely locations did not contain the file.
10. Check the Recycle Bin before expanding the search to the entire drive.

### Outcome

The scenario was used to build a safe, logical search process for locating a missing file. No actual Northstar Solutions workstation was accessed, and no unverified resolution was recorded.

---

## Concepts Learned

### Windows File System

Windows organizes information using drives, folders, subfolders, and files.

A complete file path acts like an address that tells Windows exactly where a file is stored.

Example:

```text
C:\Users\cmill\Documents\Resume.docx
```

This path identifies:

- `C:` as the drive
- `Users` as the folder containing Windows user profiles
- `cmill` as the Windows user profile
- `Documents` as the user's Documents folder
- `Resume.docx` as the file

---

### Windows User Profiles

Each Windows user normally has a separate profile stored under:

```text
C:\Users\<username>
```

A user profile commonly contains:

- Desktop
- Documents
- Downloads
- Pictures
- Music
- Videos
- AppData

A file saved under one user's profile would not normally appear in another user's Documents folder.

---

### Friendly Names and Actual Locations

Users normally refer to friendly folder names such as:

- Desktop
- Documents
- Downloads
- Pictures

Technicians also understand their actual locations, such as:

```text
C:\Users\<username>\Desktop
C:\Users\<username>\Documents
C:\Users\<username>\Downloads
C:\Users\<username>\Pictures
```

The location may differ when OneDrive or another company storage system redirects or synchronizes these folders.

---

### File Extensions

A file extension identifies the file type and usually indicates which application should open it.

Examples:

| Extension | File Type | Common Application |
|---|---|---|
| `.xlsx` | Excel workbook | Microsoft Excel |
| `.docx` | Word document | Microsoft Word |
| `.pptx` | PowerPoint presentation | Microsoft PowerPoint |
| `.pdf` | PDF document | Adobe Acrobat or browser |
| `.txt` | Plain text document | Notepad |
| `.csv` | Comma-separated values file | Excel or text editor |
| `.jpg` | Image file | Photos |
| `.png` | Image file | Photos |
| `.exe` | Windows executable | Windows |

File extensions can also help identify suspicious files such as:

```text
Invoice.pdf.exe
```

Despite containing `.pdf` in the name, the final extension shows that it is an executable program.

---

### Hidden Files and Folders

Windows hides some files and folders from users by default.

Technicians may need to view hidden items when troubleshooting locations such as:

```text
AppData
```

My File Explorer was already configured to display:

- File name extensions
- Hidden items

---

### Search Order

A technician should search from the most likely location to the least likely location instead of immediately searching the entire drive.

For a missing business file, an efficient search order may include:

1. The location identified by the user
2. Documents
3. Desktop
4. Downloads
5. Recent Files in the application
6. OneDrive or another cloud service
7. Connected removable storage
8. Windows Search
9. Recycle Bin
10. The broader drive, if necessary

---

## Hands-On Work Completed

- Opened and navigated File Explorer
- Located the Windows Documents folder
- Viewed Documents folder properties
- Identified the Windows user profile path
- Navigated to Documents using Command Prompt
- Verified file name extensions were visible
- Verified hidden items were visible
- Examined `.txt` log files
- Used file names, extensions, and locations as troubleshooting evidence

---

## Commands Used

### Display the Windows user profile

```cmd
echo %USERPROFILE%
```

Expected format:

```text
C:\Users\cmill
```

### Navigate to the user's Documents folder

```cmd
cd %USERPROFILE%\Documents
```

### Display the current Command Prompt location

```cmd
cd
```

Observed location:

```text
C:\Users\cmill\Documents
```

---

## Technical Skills Practiced

- Windows File Explorer navigation
- Command Prompt navigation
- Reading Windows file paths
- Understanding Windows user profiles
- Identifying file types
- Recognizing log files
- Investigating missing files
- Building an efficient search order
- Distinguishing symptoms from root causes
- Explaining technical reasoning clearly

---

## Lessons That Changed How I Think

- A missing file and an unknown file location are not necessarily the same problem.
- The user's symptom was an inability to locate the file, not proof that the file had been deleted.
- Users think in friendly folder names while technicians also think in actual file paths.
- Files are identified by their name, extension, and location.
- Each Windows user normally has a separate profile and personal folders.
- Start with the most likely explanation before expanding the investigation.
- Trust the information the user provides enough to investigate it, but verify it.
- Do not record a root cause or resolution that has not been confirmed.

---

## Why Companies Care

Missing files can interrupt meetings, delay customer work, affect financial reporting, and reduce employee productivity.

IT Support Analysts need to understand user profiles, file paths, cloud storage, removable storage, file extensions, and search tools so they can locate information efficiently without making unnecessary changes to the computer.

Companies also care about file extensions because they help technicians identify the correct application, recognize compatibility issues, and detect files that may be unsafe.

---

## Interview Preparation

### Question

A user says they saved a file yesterday but cannot find it today. How would you begin troubleshooting?

### Answer

I would first reassure the user that I would help investigate the issue. I would ask where they believed the file was saved, whether they remembered the full or partial file name, and whether they were using OneDrive, another cloud service, or a removable device.

I would verify that the correct Windows user was signed in and begin with the location identified by the user. If the file was not there, I would expand the search logically by checking Documents, Desktop, Downloads, the application's Recent Files list, cloud storage, Windows Search, and the Recycle Bin.

I would avoid assuming that the file was deleted until the available evidence supported that conclusion.

---

## Reflection

Today I learned that Windows folders such as Documents and Desktop are locations inside a specific user's Windows profile.

I also learned that a file has three important identifying details:

1. Its name
2. Its extension
3. Its location

The most important troubleshooting lesson was that a file may not be missing. The user may simply be looking in the wrong location, using the wrong Windows profile, or remembering the file name incorrectly.

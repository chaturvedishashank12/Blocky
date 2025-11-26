# QA Test Plan - Brokly Adventure (Final)

## 1. Smoke Testing
**Objective:** Verify the critical functionalities of the application work fine.

| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| SM-001 | Application Launch | Open `kidscode.html` in browser | Page loads. Title is "Brokly - Kids Coding Adventure". |
| SM-002 | UI Components Load | Inspect UI elements | Header, View Toggles (Blocks/JS), Speed Slider, Workspace, Game Canvas are visible. |
| SM-003 | Blockly Injection | Check Blockly area | Toolbox is visible. Workspace grid is rendered. |
| SM-004 | Game Canvas Render | Check Canvas | Grid, Rocket, and Star are rendered. |

## 2. Sanity Testing
**Objective:** Verify that the new features and bug fixes work as expected.

| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| SN-001 | Drag and Drop | Drag "Move Forward" block from toolbox to workspace | Block snaps into the workspace. |
| SN-002 | Code Execution | 1. Place "Move Forward" block.<br>2. Click "Run Code". | Rocket moves smoothly. Sound plays. |
| SN-003 | Code View Toggle | 1. Place blocks.<br>2. Click "JavaScript" toggle. | View switches to code editor style. JS code matches blocks. |
| SN-004 | Hint System | Click "Hint" button. | Overlay appears with text: "Drag the 'Move Forward' block...". |
| SN-005 | Star Rating (3 Stars) | 1. Solve Level 1 with 1 block.<br>2. Run Code. | Level Complete modal shows 3 Gold Stars. |
| SN-006 | Star Rating (1 Star) | 1. Solve Level 1 with 5 blocks (inefficient).<br>2. Run Code. | Level Complete modal shows 1 Gold Star. |
| SN-007 | Progress Saving | 1. Complete Level 1.<br>2. Refresh Page. | Level 2 is unlocked. |
| SN-008 | Reset Progress | Click "Reset Save" -> Confirm. | Progress resets to Level 1. Level 2 becomes locked. |
| SN-009 | Block Highlighting | 1. Place multiple blocks.<br>2. Click "Run Code". | Blocks highlight one by one as the rocket moves. |

## 3. Level Specific Testing
**Objective:** Verify all levels are solvable and hints are accurate.

| Level | Description | Optimal Blocks | Hint Check |
|-------|-------------|----------------|------------|
| 1 | Basic Move | 1 | "Drag the 'Move Forward'..." |
| 2 | Basic Turn | 3 | "Move forward, turn left..." |
| 3 | Obstacles | 5 | "Don't crash..." |
| 4 | The Wall | 6 | "Turn multiple times." |
| 5 | Loops | 2 | "Use 1 repeat block..." |
| 6-10 | Advanced | varies | Hints present. |

## 4. Execution Instructions
1. Open the Developer Tools (F12) to monitor for any unexpected console errors.
2. Follow the steps above manually.

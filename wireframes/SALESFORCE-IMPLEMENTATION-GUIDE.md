# Peak Performance Tracker — Salesforce Implementation Guide

## Wireframe Index

| File | View | Description |
|------|------|-------------|
| `01-tasks-view.html` | Active Tasks | Main task list with sidebar goals, overdue/today/upcoming sections |
| `02-task-detail-modal.html` | Task Detail Modal | Edit/view a single task with subtasks and activity |
| `03-goals-list-view.html` | Goals List | Card layout of all goals organized by category |
| `04-dashboard-view.html` | Dashboard Home | KPI summary, today's tasks, habit streaks, goal progress |
| `05-goal-detail-view.html` | Goal Record Detail | Full goal page with related tasks, milestones, key results |

Open any HTML file in a browser to view the interactive wireframe.

---

## Data Model (Custom Objects)

### Goal__c (Custom Object)
| Field | API Name | Type | Notes |
|-------|----------|------|-------|
| Goal Name | Name | Text(80) | Auto-number or text |
| Category | Category__c | Picklist | Career & Work, Education & Learning, Family & Relationships, Finance & Wealth, Fun & Recreation, Health & Fitness, Personal Development, Social & Community |
| Description | Description__c | Long Text Area | Rich text optional |
| Status | Status__c | Picklist | Not Started, In Progress, On Track, At Risk, Behind, Completed |
| Priority | Priority__c | Picklist | High, Medium, Low |
| Start Date | Start_Date__c | Date | |
| Due Date | Due_Date__c | Date | |
| Progress | Progress__c | Percent | Roll-up or manual |
| Owner | OwnerId | Lookup(User) | Standard field |

### Task__c (Custom Object)
> Use a custom Task__c rather than standard Activity/Task to avoid limitations on custom fields and relationships.

| Field | API Name | Type | Notes |
|-------|----------|------|-------|
| Subject | Name | Text(80) | |
| Goal | Goal__c | Master-Detail(Goal__c) | Links task to parent goal |
| Description | Description__c | Long Text Area | |
| Status | Status__c | Picklist | Not Started, In Progress, Completed, Deferred |
| Priority | Priority__c | Picklist | High, Medium, Low |
| Due Date | Due_Date__c | Date | |
| Assigned To | Assigned_To__c | Lookup(User) | |
| Is Overdue | Is_Overdue__c | Formula(Checkbox) | `Due_Date__c < TODAY() && Status__c != 'Completed'` |
| Category (Formula) | Category__c | Formula(Text) | `Goal__r.Category__c` |

### Goal_Category__c (Optional — for dynamic categories)
| Field | API Name | Type |
|-------|----------|------|
| Category Name | Name | Text(40) |
| Icon | Icon__c | Text(20) |
| Color | Color__c | Text(7) |
| Sort Order | Sort_Order__c | Number |

### Milestone__c
| Field | API Name | Type |
|-------|----------|------|
| Milestone Name | Name | Text(80) |
| Goal | Goal__c | Master-Detail(Goal__c) |
| Target Date | Target_Date__c | Date |
| Status | Status__c | Picklist (Pending, In Progress, Completed) |
| Sort Order | Sort_Order__c | Number |

### Key_Result__c
| Field | API Name | Type |
|-------|----------|------|
| Name | Name | Text(80) |
| Goal | Goal__c | Master-Detail(Goal__c) |
| Target Value | Target_Value__c | Number |
| Current Value | Current_Value__c | Number |
| Unit | Unit__c | Text(20) |
| Progress | Progress__c | Formula(Percent) — `Current_Value__c / Target_Value__c` |

### Habit__c
| Field | API Name | Type |
|-------|----------|------|
| Habit Name | Name | Text(80) |
| Frequency | Frequency__c | Picklist (Daily, Weekly, Custom) |
| Goal | Goal__c | Lookup(Goal__c) — optional link |
| Current Streak | Current_Streak__c | Number | Roll-up or Apex |

### Habit_Log__c
| Field | API Name | Type |
|-------|----------|------|
| Habit | Habit__c | Master-Detail(Habit__c) |
| Date | Date__c | Date |
| Completed | Completed__c | Checkbox |

---

## Wireframe → Salesforce Component Mapping

### 01 — Tasks View (`01-tasks-view.html`)

| Wireframe Element | Salesforce Implementation |
|-------------------|--------------------------|
| Global Header | Standard Lightning App Header (Lightning App: "Peak Performance") |
| Navigation Tab Bar | Lightning App Navigation (Tabs: Home, Dashboard, Goals, Tasks, Habits, Vision Board, Journal, Reports) |
| Left Sidebar (Goals by Category) | **Lightning Web Component (LWC)** — `goalCategorySidebar` using Tree component or custom accordion |
| Summary Strip (Overdue/Today/Upcoming counts) | LWC with aggregate SOQL: `SELECT COUNT(Id), Is_Overdue__c FROM Task__c GROUP BY ...` |
| Filter Bar (Active/Completed/All + dropdowns) | LWC with `lightning-button-group` and `lightning-combobox` |
| Task Cards (list) | LWC — `taskListCard` iterating over `Task__c` records, using `lightning-card` wrappers |
| Task Checkbox | LWC `lightning-input` type=checkbox with Apex to update Status__c |
| Priority Badges | LWC `lightning-badge` with dynamic variant |
| New Task Button | `lightning-button` triggering `lightning-record-edit-form` modal |

### 02 — Task Detail Modal (`02-task-detail-modal.html`)

| Wireframe Element | Salesforce Implementation |
|-------------------|--------------------------|
| Modal Container | `lightning-modal` (LWC) or `lightning-overlay-library` |
| Form Fields | `lightning-record-edit-form` with `lightning-input-field` for each field |
| Related Goal Section | `lightning-record-view-form` for Goal__c lookup display |
| Subtasks Section | Child LWC querying child Task__c records (self-referential lookup) |
| Activity Timeline | `lightning-activity-timeline` or custom LWC using Task__c history tracking |
| Mark Complete Button | Apex controller method to set Status__c = 'Completed' |

### 03 — Goals List View (`03-goals-list-view.html`)

| Wireframe Element | Salesforce Implementation |
|-------------------|--------------------------|
| Page Header | `lightning-page-header` with actions |
| View Tabs (By Category / All / On Track / At Risk) | `lightning-tabset` with filtered queries |
| Category Section Headers | LWC iterating unique Category__c values |
| Goal Cards (grid) | LWC `goalCard` in CSS Grid layout, each card using `lightning-card` |
| Progress Bar | `lightning-progress-bar` with `value` bound to Goal__c.Progress__c |
| Status Badges | Custom CSS classes with `lightning-badge` |
| Overdue/Active task counts | SOQL rollup in Apex controller per Goal |

### 04 — Dashboard (`04-dashboard-view.html`)

| Wireframe Element | Salesforce Implementation |
|-------------------|--------------------------|
| Welcome Banner | Custom LWC `dashboardWelcome` with dynamic greeting + aggregate counts |
| KPI Summary Row | LWC `kpiSummaryCards` — 4x `lightning-card` with aggregate SOQL |
| Today's Tasks | LWC querying `Task__c WHERE Due_Date__c = TODAY AND Status__c != 'Completed'` |
| Overdue Tasks snippet | Same LWC with `WHERE Is_Overdue__c = true LIMIT 3` |
| Habit Streaks | LWC `habitStreakTracker` querying Habit_Log__c for last 14 days |
| Goal Progress list | LWC with `lightning-progress-bar` per Goal__c ordered by Progress__c DESC |
| Donut Chart | `lightning-chart` (if available) or Chart.js in LWC (use `lwc:dom="manual"`) |
| Recent Activity | LWC querying recent Task__c/Goal__c records by LastModifiedDate |

### 05 — Goal Detail (`05-goal-detail-view.html`)

| Wireframe Element | Salesforce Implementation |
|-------------------|--------------------------|
| Record Header | Lightning Record Page — `lightning-record-view-form` or Compact Layout |
| Highlights Panel | Compact Layout fields (configure in Object Manager) |
| Progress Bar | LWC `goalProgressBar` bound to Progress__c |
| Related Tasks table | LWC `relatedTaskList` or Related List (Enhanced) on Lightning Record Page |
| Milestones timeline | LWC `milestoneTimeline` querying Milestone__c ordered by Sort_Order__c |
| Key Results section | LWC `keyResultTracker` with inline progress bars |
| Notes / Chatter | Standard Chatter component (`forceChatter:publisher` + `forceChatter:feed`) |
| Documents | Standard Files Related List or custom LWC |
| Detail Sidebar fields | `lightning-record-view-form` with `lightning-output-field` |

---

## Lightning App Configuration

### App: Peak Performance Tracker
- **Type:** Lightning App (Console or Standard)
- **Navigation:** Tab-based
- **Utility Bar Items:** (optional) Notes, Recent Items

### Navigation Tabs
| Tab Label | Target |
|-----------|--------|
| Home | Lightning App Home Page |
| Dashboard | Custom Tab → LWC `peakDashboard` |
| Goals | Goal__c Object Tab (Card view via List View) |
| Tasks | Task__c Object Tab (List view) |
| Habits | Habit__c Object Tab |
| Vision Board | Custom Tab → LWC `visionBoard` |
| Journal | Custom Tab → LWC or Custom Object |
| Reports | Standard Reports Tab (filtered folder) |

### Lightning Record Pages (Flexipage)
- **Goal Record Page:** Two-column layout matching wireframe 05
  - Left: Related Tasks, Milestones, Chatter
  - Right: Detail fields, Description, Key Results, Documents
- **Task Record Page:** Single-column detail with Related Goal highlight

---

## Apex Controllers Needed

| Controller | Methods |
|------------|---------|
| `GoalController` | `getGoalsByCategory()`, `getGoalDetail(goalId)`, `updateGoalProgress(goalId)` |
| `TaskController` | `getTasksByTimeline(filter)`, `getTasksByGoal(goalId)`, `completeTask(taskId)`, `createTask(task)` |
| `DashboardController` | `getDashboardMetrics()`, `getTodaysTasks()`, `getOverdueTasks()` |
| `HabitController` | `getHabitStreaks(days)`, `logHabitCompletion(habitId, date)` |
| `MilestoneController` | `getMilestones(goalId)`, `updateMilestoneStatus(milestoneId, status)` |

---

## Deployment Steps (Sandbox Demo)

1. **Create Custom Objects:** Goal__c, Task__c, Milestone__c, Key_Result__c, Habit__c, Habit_Log__c
2. **Create Fields:** As defined in data model above
3. **Build LWC Components:** Start with `goalCategorySidebar`, `taskListCard`, `goalCard`, `peakDashboard`
4. **Create Apex Controllers:** Wire up SOQL queries to LWC
5. **Configure Lightning App:** "Peak Performance Tracker" with navigation tabs
6. **Build Lightning Record Pages:** Goal and Task detail pages in App Builder
7. **Load Sample Data:** Use Data Import Wizard or Apex script to populate demo data
8. **Assign Profiles/Permission Sets:** Grant access to custom objects and app

---

## Notes

- These wireframes use Salesforce Lightning Design System (SLDS) styling conventions
- All wireframes are self-contained HTML files that can be opened in any browser
- Colors and typography match the SLDS specification for Lightning Experience
- The wireframes are interlinked — navigation tabs link between the views
- For the actual sandbox build, use SLDS utility classes in LWC templates for consistent styling

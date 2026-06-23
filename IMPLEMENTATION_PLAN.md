# Qwenmap3 Implementation Plan

> **For Hermes:** Use subagent-driven-development skill to implement this plan task-by-task.

**Goal:** Build an elite security engineering Android frontend for Nmap with intent-driven UI, distributed reconnaissance, and real-time visualization.

**Architecture:** Cross-compiled ARM64 Nmap binary with background daemon, embedded graph database, modern UI with Jetpack Compose/Flutter, and distributed operations via secure websockets.

**Tech Stack:** Android (Kotlin/Java), Nmap (ARM64 cross-compiled), Graph Database (Realm/Neo4j derivative), Jetpack Compose/Flutter, WebSockets/MQTT

---

## Phase 1: Project Setup and Core Architecture

### Task 1: Initialize Android Project Structure

**Objective:** Create the basic Android project structure with proper directory organization

**Files:**
- Create: `app/src/main/java/com/qwenmap3/`
- Create: `app/src/main/res/layout/`
- Create: `app/src/main/res/values/`
- Create: `app/build.gradle`
- Create: `settings.gradle`

**Implementation Steps:**
1. Create project directory structure
2. Create build.gradle file with Android dependencies
3. Create settings.gradle file
4. Commit changes

### Task 2: Integrate Cross-Compiled Nmap Binary

**Objective:** Embed the ARM64 Nmap binary in the Android project for native execution

**Files:**
- Create: `app/src/main/jniLibs/arm64-v8a/nmap`
- Create: `app/src/main/java/com/qwenmap3/core/NmapExecutor.kt`

**Implementation Steps:**
1. Create directory for native binaries
2. Create NmapExecutor class for executing Nmap commands
3. Test Nmap execution
4. Commit changes

## Phase 2: User Interface Implementation

### Task 3: Create Visual Command Constructor UI

**Objective:** Build the drag-and-drop builder interface for constructing Nmap commands visually

**Files:**
- Create: `app/src/main/java/com/qwenmap3/ui/CommandBuilderScreen.kt`
- Create: `app/src/main/java/com/qwenmap3/ui/components/ScanTypeToggle.kt`
- Create: `app/src/main/java/com/qwenmap3/ui/components/TimingSlider.kt`

**Implementation Steps:**
1. Create ScanTypeToggle component
2. Create TimingSlider component
3. Create CommandBuilderScreen
4. Add live command preview
5. Commit changes

### Task 4: Implement Live Topology Canvas

**Objective:** Create a real-time 3D node graph visualization for network discovery

**Files:**
- Create: `app/src/main/java/com/qwenmap3/ui/TopologyCanvas.kt`
- Create: `app/src/main/java/com/qwenmap3/model/NetworkNode.kt`

**Implementation Steps:**
1. Create NetworkNode model
2. Create TopologyCanvas composable
3. Implement node drawing and connections
4. Add node selection functionality
5. Commit changes

## Phase 3: Core Engine and Data Layer

### Task 5: Implement Background Daemon for Nmap Execution

**Objective:** Create a background service that can run Nmap scans continuously even when the app is in the background

**Files:**
- Create: `app/src/main/java/com/qwenmap3/service/NmapScanService.kt`
- Create: `app/src/main/java/com/qwenmap3/core/ScanResultParser.kt`

**Implementation Steps:**
1. Create NmapScanService
2. Add service to AndroidManifest.xml
3. Create ScanResultParser to parse Nmap output
4. Test background scanning
5. Commit changes

### Task 6: Implement Graph Database for Network Data

**Objective:** Set up an embedded graph database to store network topology and scan history

**Files:**
- Create: `app/src/main/java/com/qwenmap3/database/NetworkDatabase.kt`
- Create: `app/src/main/java/com/qwenmap3/database/ScanHistoryDao.kt`

**Implementation Steps:**
1. Add Room dependencies to build.gradle
2. Create database entities (Scan, Host, Port)
3. Create DAOs for database operations
4. Create Database class with Room
5. Test database operations
6. Commit changes

## Phase 4: Advanced Features

### Task 7: Implement Distributed Operations Framework

**Objective:** Create a secure websocket-based relay mechanism for distributed scanning

**Files:**
- Create: `app/src/main/java/com/qwenmap3/network/WebSocketClient.kt`
- Create: `app/src/main/java/com/qwenmap3/network/RelayEngine.kt`

**Implementation Steps:**
1. Add websocket dependency to build.gradle
2. Create WebSocketClient
3. Create RelayEngine
4. Test relay functionality
5. Commit changes

### Task 8: Implement NSE Scripting Engine Integration

**Objective:** Create a visual interface for selecting and chaining Nmap Scripting Engine scripts

**Files:**
- Create: `app/src/main/java/com/qwenmap3/nse/ScriptManager.kt`
- Create: `app/src/main/java/com/qwenmap3/ui/NseScriptBrowser.kt`

**Implementation Steps:**
1. Create ScriptManager
2. Create NseScriptBrowser UI
3. Test script selection and chaining
4. Commit changes

## Phase 5: Testing and Validation

### Task 9: Create Unit Tests for Core Components

**Objective:** Write comprehensive unit tests for the core functionality

**Files:**
- Create: `app/src/test/java/com/qwenmap3/core/NmapExecutorTest.kt`
- Create: `app/src/test/java/com/qwenmap3/database/NetworkDatabaseTest.kt`

**Implementation Steps:**
1. Create NmapExecutorTest
2. Create NetworkDatabaseTest
3. Run tests and fix issues
4. Commit changes

## Phase 6: Documentation and Finalization

### Task 10: Create User Guide and Documentation

**Objective:** Document the app's features and usage for end users

**Files:**
- Create: `docs/user-guide.md`
- Create: `docs/developer-guide.md`
- Update: `README.md`

**Implementation Steps:**
1. Update README.md with project overview
2. Create user guide documentation
3. Create developer guide documentation
4. Final commit

## Execution Approach

Plan complete and saved to `/data/data/com.termux/files/home/.hermes/projects/qwenmap3/.hermes/plans/2026-06-23_001400-qwenmap3-implementation-plan.md`. 

Ready to execute using subagent-driven-development — I'll dispatch a fresh subagent per task with two-stage review (spec compliance then code quality). Shall I proceed with implementation?
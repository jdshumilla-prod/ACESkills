# IBM Bob Shell Labs for App Connect Enterprise Toolkit

## Overview

This hands-on lab guide teaches you how to use IBM Bob Shell — an AI-powered assistant integrated into the IBM App Connect Enterprise (ACE) Toolkit. You'll learn to leverage Bob Shell's natural language interface to create message flows, generate ESQL code, and analyze existing implementations.

## Prerequisites

#### Install IBM Bob Shell

**On Mac:**

```bash
curl -fsSL https://bob.ibm.com/download/bobshell.sh | bash
```

**On Windows:**

```powershell
powershell -ep Bypass 'irm -Uri "https://bob.ibm.com/download/bobshell.ps1" | iex'
```

**On Linux:**

```bash
curl -fsSL https://bob.ibm.com/download/bobshell.sh | bash
```

## Installing ACE Toolkit

Complete steps 1–3 as outlined at:

- [IBM App Connect Enterprise — Download and Get Started](https://www.ibm.com/docs/en/app-connect/13.0.x?topic=gsace-download-app-connect-enterprise-evaluation-edition-get-started)

# Configuring the IBM Bob Shell in the ACE Toolkit

## Add Bob Skills to workspace

1. In the control bar along the top of the screen, click the blue computer icon. Choose `Local Terminal`![alt text](images/image-15.png)

   Click **OK** to launch the terminal.


2. Navigate from the root directory to the workspace directory:
   ```bash
   cd IBM/ACET13/workspace
   ```
3. Make a new directory called `.bob`:
   ```bash
   mkdir .bob
   ```
4. Navigate to `.bob`:

   ```bash
   cd .bob
   ```

5. Clone the skills repo:
   ```bash
   git clone https://github.com/ot4i/ace-bob.git
   ```
## Setting Up IBM Bob Shell in ACE Toolkit

### Step 1: Open Terminal Preferences

On Mac,
Start the ACE Toolkit and from the Toolkit's Window menu choose **Preferences**.


> On Mac: Select `IBM App Connect Enterprise Toolkit` → `Settings`
> On Windows: Select `Window` → `Prefreences`
![alt text](images/image-4.png)


When the Preferences pop-up opens, navigate to the section **Terminal > Local Terminal** and click the **Add** button (on the right hand side of the window).

![alt text](images/image-2.png)

### Step 2: Configure the IBM Bob Shell Terminal

In the resulting dialog provide the following details and then click the **Add** button:

- **Name** = `IBM Bob Shell`
- **Windows Path** = `C:\Users\<YOURUSERNAME>\AppData\Roaming\npm\Bob.cmd`
- **Mac Path** = `/opt/homebrew/bin/bob`
![alt text](images/image-5.png)

### Step 3: Set Initial Working Directory

Control will return back to the previous Preferences window. From the drop-down menu change the **Initial Working Directory** to be **Eclipse workspace** and then click the **Apply and Close** button.

![alt text](images/image-6.png)

### Step 4: Configure Terminal Theme

From the **Window** menu, (Mac: `IBM App Connect Enterprise Toolkit` → `Settings`) choose **Preferences** again. When the Preferences window opens, use the filter to navigate to the section **Terminal**. From the **Presets** drop-down, select **Eclipse Dark** and click the **Apply and Close** button.

![alt text](images/image-7.png)

### Step 5: Open the Terminal

From the top Toolbar in the Toolkit, click the **Terminal** shortcut.
![alt text](images/image-9.png)
### Step 6: Launch IBM Bob Shell

From the **Launch Terminal** pop-up, select **IBM Bob Shell** from the **Choose terminal** dropdown and click **OK**.
![alt text](images/image-11.png)

An IBM Bob Shell Terminal will open. By default it will be located at the bottom of the screen. You can drag the terminal window to the right side of your screen.

### Step 7: Accept the IBM Bob License (First Use Only)

Scroll down and (on first use) you will be presented with a dialog to accept the **IBM Bob License**.
![alt text](images/image-12.png)
### Step 8: Trust the Folder

Next you will be asked to **trust the folder**. Due to our earlier set-up we have chosen to launch IBM Bob's workspace to match the ACE Toolkit's Eclipse workspace directory. This makes it easier to use IBM Bob to interact with ACE Toolkit files in the local workspace.
![alt text](images/image-13.png)

> **Note:** If you've already been using IBM Bob then you may be asked to allow trust of other directories as well. Once you have made these decisions the IBM Bob Shell will be ready to respond to queries.
![alt text](images/image-14.png)

## Starting with Bob

#### Step 1: Open the ACE Toolkit

1. Ensure you're in the **Integration Development** perspective.
   ![alt text](images/integration-dev-perspective.png)

   - If you do not see that view, go to `Window` → `Perspective` → `Open Perspective` → `Integration Development`.

#### Step 2: Open IBM Bob Shell within ACE Toolkit


1. You should see a **chat interface** with an input field.
   ![alt text](images/bob-splitscreen-ace.png)

#### Step 3: Explore Bob Shell Capabilities

Ask Bob about its capabilities:

```
What can you help me with in ACE development?
```

1. **Review Bob's response**, which should cover:

   - Creating message flows from descriptions
   - Generating ESQL code for transformations
   - Debugging flows and troubleshooting errors
   - Explaining existing code and flows
   - Providing best practices recommendations
   - Optimizing performance
   - Security analysis

2. **Test Bob's understanding** with a follow-up:

   ```
   Can you explain what an HTTPInput node does?
   ```

3. **Verify** that Bob provides a clear, accurate explanation.

4. **Ask Bob for guidance**, for example:
   ```
   Create a comprehensive guide for moving App Connect Enterprise integrations to containers.
   What are the considerations to move an App Connect Enterprise integration to containers?
   ```

#### Step 4: Practice Basic Bob Shell Commands

Try these commands to familiarize yourself with Bob Shell:

1. **Ask about best practices**:

   ```
   What are the best practices for error handling in ACE message flows?
   ```

2. **Request code examples**:
   ```
   Show me an example of iterating through an XML array in ESQL
   ```

### Expected Outcome

- ✅ IBM Bob Shell is active and responsive
- ✅ You can interact with Bob through natural language
- ✅ Help commands are accessible

## Lab 1: Using Bob Shell to Create a Complex XML to JSON Transformation Flow

### Objective

Learn how to leverage IBM Bob Shell to design and implement an advanced message flow with ESQL-based transformations, converting XML input to JSON output with data manipulation.

### Key Learning Points

- Describing complex transformation requirements to Bob Shell
- Generating ESQL code through conversational prompts
- Iterating on code with Bob's assistance
- Understanding Bob's code explanations

### Step 1.1: Prompt Bob Shell

**Open IBM Bob Shell**:
![alt text](images/open-bob-shell.png)

**Provide a comprehensive prompt**:

```
I need to create a message flow called XMLtoJSON that transforms customer data from XML to JSON format. Use the appropriate skills in the ace-bob/skills directory. Here are the requirements:

INPUT: XML with this structure:
- Customer/CustomerID
- Customer/Name/FirstName and LastName (nested)
- Customer/Email
- Customer/Orders/Order (array) with OrderID and Amount

OUTPUT: JSON with this structure:
- customerId (from CustomerID)
- fullName (combine FirstName + LastName)
- email (copy as-is)
- orders array (transform each Order)
- totalAmount (sum of all order amounts)

FLOW DESIGN:
- HTTPInput node on /transform path accepting XML
- Compute node with ESQL for transformation logic
- HTTPReply node to return JSON

Create this flow and generate the ESQL code on an application called XMLTransformation using code mode.

```

**Expect a response similar to:**
![alt text](images/XMLtoJSON-bob-output.png)

### Step 1.2: Review Bob's Response

Wait for Bob's comprehensive response outlining the solution, and allow any permissions requested by Bob as it generates.

**Ask clarifying questions** if needed to better understand the implementation.

### Step 1.3: Import the Project

1. **Open the import wizard** by going to `File` → `Import...`
2. **Select import existing project**, navigating to `General` → `Existing projects into workspace`.
   ![alt text](images/import-wizard-existing.png)
3. **Navigate to the XMLTransformation root directory**.
   ![alt text](images/XMLtoJSON-finder-directory.png)
4. **Open the XMLTransformation app directory**.
   ![alt text](images/XMLtoJSON-import-project-directory.png)

Select the **XMLTransformation** project and select **Finish**.

### Troubleshooting Steps

As with any generative AI, errors are possible during generation. If Bob creates files with errors or the project does not deploy correctly:

1. Click the **Problems** tab in the bottom of the center panel.
2. Review the list of errors and identify the items related to the project you just generated.
3. Select the errors you want Bob to help fix.
4. Right-click the selected errors and choose **Copy**.
5. Paste the copied errors into Bob.
6. Ask Bob to explain what the errors mean and update the generated files to fix them.
7. After Bob makes changes, review the files, save them, and check the **Problems** tab again.
8. Repeat this process until the remaining items are only warnings or the errors are resolved.

This is often the fastest way to help Bob correct generation issues using the exact toolkit error messages.

## Test Flow

#### Create an Integration Server

In the bottom left panel of the ACE Toolkit, right-click on **Integration servers → Create a local integration server**. Keep all settings as-is and click **Finish**.

![alt text](images/image-8.png)

**Send Request:**

1. In the **Application Development** pane, open `XMLTransformation` → `XMLtoJSON.msgflow`.
2. Start the Flow Exerciser / Start Recording (or click the Flow Exerciser icon).
   ![alt text](images/XMLtoJSON-flow-exercisor.png)
3. Click `Ok` to push the flow to an integration server.
   ![alt text](images/XMLtoJSON-deploy-flow-request.png)
4. In a browser, navigate to `https://localhost:7600`. You'll notice the **XMLTransformation** application is listed.
5. Click on the application, then click on the **XMLtoJSON** message flow. Click on **Flow Statistics**.
6. Return to the **ACE Toolkit** and navigate to **Send Message** to create a sample input message.
   ![alt text](images/XMLtoJSON-message-pane.png)
7. Create this message:
   ![alt text](images/XMLtoJSON-new-message.png)

   Paste this XML message in **Message Details**:

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <Customer>
       <CustomerID>CUST12345</CustomerID>
       <Name>
           <FirstName>John</FirstName>
           <LastName>Smith</LastName>
       </Name>
       <Email>john.smith@example.com</Email>
       <Orders>
           <Order>
               <OrderID>ORD001</OrderID>
               <Amount>150.50</Amount>
           </Order>
           <Order>
               <OrderID>ORD002</OrderID>
               <Amount>275.75</Amount>
           </Order>
           <Order>
               <OrderID>ORD003</OrderID>
               <Amount>89.99</Amount>
           </Order>
       </Orders>
   </Customer>
   ```

6. Send the message.
   ![alt text](images/XMLtoJSON-send-message.png)

   > **Note:** If you face errors, give Bob Shell your input to make changes and repeat as necessary.

7. The Flow Exerciser will highlight the path and capture the input and output message assemblies for each node.

   Expected response:

   ```json
   {
     "customerId": "CUST12345",
     "fullName": "John Smith",
     "email": "john.smith@example.com",
     "orders": {
       "orderId": "ORD003",
       "amount": 89.99
     },
     "totalAmount": 516.24
   }
   ```

   ![alt text](images/XMLtoJSON-expected.png)


#### Step 1.4: Verify Flow Statistics


   - Navigate back to your browser to see a spike in the **Total Input Messages** graph, confirming the request was received and processed.

![alt text](images/image-16.png)
## Lab 2: Using Bob Shell to Analyze Existing Artifacts

### Objective

Learn how to use IBM Bob Shell to analyze and understand existing ACE artifacts, including message flows and ESQL code from IBM's tutorial gallery.

### Step 2.1: Navigate to ACE Toolkit Tutorials

- Navigate to **ACE toolkit** → `Help` → `Tutorials Gallery`
  ![alt text](images/tutorial_gallery.png)

### Step 2.2: Search for Transformation Tutorial

- In the search bar type, `Transformation` and press **Enter**
  ![alt text](images/tutorial-search.png)

### Step 2.3: Select the Tutorial

- Scroll down to select:

```
Transformation using ESQL in a message flow
```

![alt text](images/transformation-using-esql.png)

- Then click **Start** and **Import**
  ![alt text](images/import-tutorial-transform-using-esql.png)

### Step 2.4: Analyze with Bob Shell

Navigate to Bob Terminal and type in the following prompt:

```
Explain the purpose of the message flow called Transformation ESQL including a summary of the Compute node's ESQL Logic!
```

### Expected Outcome

Bob will provide a comprehensive explanation of the message flow and the ESQL logic in the Compute node.

#### Transformation_ESQL Message Flow Purpose

The Transformation_ESQL message flow is a web service that transforms XML invoice data into a different XML statement format. It receives HTTP requests containing sales invoices and returns reformatted monthly statements.

#### Message Flow Architecture

The flow consists of three nodes:

1. HTTP Input - Receives HTTP requests at /Transformation_ESQL endpoint with XMLNSC domain
2. Compute - Transforms the input XML structure using ESQL logic
3. HTTP Reply - Returns the transformed XML response

#### Compute Node ESQL Logic Summary

The Transformation_Compute module performs the following transformation:

**Input Structure:** SaleEnvelope/SaleList/Invoice elements containing:

- Customer initials and surname
- Balance
- Multiple Item elements (Description, Price, Quantity)
- Currency

**Output Structure:** SaleEnvelope/SaleList/Statement elements containing:

- Statement attributes (Type="Monthly", Style="Full")
- Customer information (combined Initials, Name, Balance)
- Purchases with Article elements
- Total Amount with Currency attribute

**Key Transformation Logic:**

1. Iterates through each Invoice using WHILE loop with reference navigation
2. Creates Statement elements with Monthly/Full attributes
3. Combines customer initials from two Initial fields into one
4. Processes each Item within an invoice:
   - Applies 1.6x markup to the price (60% markup)
   - Creates Article elements with Description, Cost, and Quantity
   - Calculates running total
5. Sets final Amount with currency attribute
6. Preserves message headers from input to output

## Lab 3: Using Bob Shell to create XML file to JSON file message flow

### Objective

Learn how to use IBM Bob Shell to create a file-based message flow that reads XML input, transforms it to JSON using a Compute node, and writes the output to a file.

### Step 3.1: Create a new Application Named Example

Right-click on the Application Development window, New → Application. Name the application Example.
![alt text](images/lab4-create-app.png)

Right click on the 'Example' Application, **New → Other → Search for XML** and select **XML File** from the dropdown.
![alt text](images/lab4-create-xml.png)

Create a new `input.xml` file, in the `input.xml` window click on the **Source** tab and paste the following code in the source view.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<SaleEnvelope>
    <Header>
        <SaleListCount>2</SaleListCount>
        <TransformationType>xsl</TransformationType>
    </Header>
    <SaleList>
        <Invoice>
            <Initial>K</Initial>
            <Initial>A</Initial>
            <Surname>Braithwaite</Surname>
            <Item>
                <Code>00</Code>
                <Code>01</Code>
                <Code>02</Code>
                <Description>Twister</Description>
                <Category>Games</Category>
                <Price>00.30</Price>
                <Quantity>01</Quantity>
            </Item>
            <Item>
                <Code>02</Code>
                <Code>03</Code>
                <Code>01</Code>
                <Description>The Times Newspaper</Description>
                <Category>Books and Media</Category>
                <Price>00.20</Price>
                <Quantity>01</Quantity>
            </Item>
            <Balance>00.50</Balance>
            <Currency>Sterling</Currency>
        </Invoice>
        <Invoice>
            <Initial>T</Initial>
            <Initial>J</Initial>
            <Surname>Dunnwin</Surname>
            <Item>
                <Code>04</Code>
                <Code>95</Code>
                <Code>01</Code>
                <Description>The Origin of Species</Description>
                <Category>Books and Media</Category>
                <Price>22.34</Price>
                <Quantity>02</Quantity>
            </Item>
            <Item>
                <Code>05</Code>
                <Code>12</Code>
                <Code>03</Code>
                <Description>Monopoly Board Game</Description>
                <Category>Games</Category>
                <Price>15.99</Price>
                <Quantity>01</Quantity>
            </Item>
            <Balance>60.67</Balance>
            <Currency>Sterling</Currency>
        </Invoice>
    </SaleList>
</SaleEnvelope>
```

Save the file.

### Step 3.2: Open IBM Bob Shell

Give Bob the prompt below:

```text
In the existing ACE Application project called "Example", create a message flow named "FileTransform" with the following components:

1. File Input node:
   - Input directory: CURRENT WORKSPACE DIRECTORY
   - Filename pattern: input.xml
   - Message domain: XMLNSC

2. Compute node:
   - Create ESQL module named FileTransform_Compute
   - Transform XML to JSON format
   - Handle nested XML elements
   - Handle repeated XML elements as JSON arrays
   - Preserve the complete XML structure in JSON

3. File Output node:
   - Output directory: CURRENT WORKSPACE DIRECTORY
   - Output filename: output.json

Create the complete message flow file (.msgflow) and ESQL file with the transformation logic.
```
### Step 3.3: Import Flow and Configure

1. Right click on the Application Development panel (left of the screen) and select "Refresh". The application flow should now appear in the Example application.
2. Click on the application flow `FileTransform.msgflow` and click on the File Input box. **Ensure that the input directory is set to the workspace, not the Example application.** If it is set to Example, simply remove that from the path. Repeat this same step with the output box.

   ![alt text](images/Example-Flow.png)

### 3.6 Test the Flow:

1. In the **Application Development** pane, open `Example` → `FileTransform.msgflow`.
2. Start the Flow Exerciser / Start Recording (or click the Flow Exerciser icon).
   ![alt text](images/Example-Recording.png)
3. Click `Ok` to push the flow to an integration server.
   ![alt text](images/XMLtoJSON-deploy-flow-request.png)
4. In a browser, navigate to `https://localhost:7600`. You'll notice the **Example** application is listed.
5. Click on the application, then click on the **FileTransform** message flow. Click on **Flow Statistics**.


6. Open File Explorer/Finder and navigate to the directory of your workspace. If you are unsure of the path, it should appear in the top banner of the ACE Toolkit window.
   ![alt text](images/workspace-path.png)

7. Copy the `input.xml` file from the Example directory to the workspace directory (parent directory).
8. After a few seconds, `input.xml` should dissapear and be replaced with `output.json`.
   ![alt text](images/json-output.png)


### 3.7 Verify Results:
- Open output.json to verify the XML was correctly transformed to JSON with arrays for repeated elements
- Return to your browser to see a spike in the flow statistics for the FileTransform flow.

### Troubleshooting Steps

As with any generative AI, errors are possible during generation. If Bob creates files with errors or the project does not deploy correctly:

1. Click the **Problems** tab in the bottom of the center panel.
2. Review the list of errors and identify the items related to the project you just generated.
3. Select the errors you want Bob to help fix.
4. Right-click the selected errors and choose **Copy**.
5. Paste the copied errors into Bob.
6. Ask Bob to explain what the errors mean and update the generated files to fix them.
7. After Bob makes changes, review the files, save them, and check the **Problems** tab again.
8. Repeat this process until the remaining items are only warnings or the errors are resolved.

This is often the fastest way to help Bob correct generation issues using the exact toolkit error messages.

# Lab 4: ACE Containerization Strategy

## Overview

This lab demonstrates how to use Bob AI Assistant to create a comprehensive strategic plan for moving IBM App Connect Enterprise integrations to containers. Bob will generate a detailed guide covering all aspects of containerization including technical considerations, deployment strategies, testing approaches, and operational best practices.

**What You'll Build:**

- Comprehensive containerization strategy document
- Technical architecture guidance
- Migration planning framework
- Best practices and common pitfalls guide

---

### Step 4.1: Open IBM Bob Shell

Copy and paste the following prompt into Bob AI Assistant:

```
Create a comprehensive guide for moving App Connect Enterprise integrations to containers. What are the considerations to move an App Connect Enterprise integration to containers?
```

---

## Summary

After completing this lab, you will have a comprehensive containerization strategy guide covering all aspects of moving IBM App Connect Enterprise integrations to containers:

**Strategic Value:**
This guide provides a complete framework for planning and executing ACE containerization projects, from initial assessment through production operations, with platform-specific guidance and proven best practices.

# Lab 5: DFDL Schema Creation

## Overview

This lab demonstrates how to use Bob AI Assistant to create a DFDL (Data Format Description Language) schema for parsing comma-separated data in IBM App Connect Enterprise. Bob will generate a complete DFDL schema that can parse CSV files with proper field definitions, validation rules, and comprehensive documentation.

**What You'll Build:**

- DFDL schema for CSV parsing
- Sample CSV data files
- Schema documentation
- Validation examples

---

### Step 5.1: Open IBM Bob Shell

Copy and paste the following prompt into Bob AI Assistant:

```
Create a DFDL schema for App Connect Enterprise that parses comma-separated data.

Sample data format:
name,title,phone,email

Requirements:
- Define DFDL schema for CSV format
- Support header row
- Handle quoted fields
- Support multiple records
- Include validation rules
- Add comprehensive annotations

Schema specifications:
- Field separator: comma (,)
- Text encoding: UTF-8
- Line ending: CRLF or LF
- Quote character: double quote (")
- Escape character: backslash (\)

Create the schema in a application named dfdl-to-json-transformation.

Include:
1. DFDL schema file (.xsd)
2. Sample CSV data file
3. Documentation explaining the schema
4. Validation examples
5. Usage instructions
```

---

## What Bob Will Create

Bob will generate a complete DFDL schema project:

```
dfdl-to-json-transformation/
├── Implementation/
│   └── EmployeeData.xsd                 # DFDL schema
├── test-cases/
│   ├── sample-employee-data.csv         # Sample CSV data
│   └── expected-output.json             # Expected parsed result
├── project.json                          # Project configuration
└── README.md                             # Schema documentation
```

---

### Step 5.2: Import the Project

1. **Open the import wizard** by going to `File` → `Import...`
2. **Select import existing project**, navigating to `General` → `Existing projects into workspace`.

   ![alt text](images/import-wizard-existing.png)

3. Navigate to the `dfdl-to-json-transformation` root directory.
4. Make sure that `Copy projects into workspace` is checked. Open the `dfdl-to-json-transformation` app directory.

   ![alt text](images/import_dfdl.png)

### Step 5.3: Test Parse Model

1. Expand the dfdl-to-json-transformation application in the top left panel.

   ![alt text](images/expanded-window.png)

2. Click on the .xsd file, usually named `CSVSchema.xsd`.
3. In the center panel, click on `Test Parse Model`.
4. For Parser Input, select the `Content from a data file` option, then select `Browse`.

   ![alt text](images/test-parse.png)

5. Inside the `dfdl-to-json-transformation` folder, select `samples` and then `sample-data.csv`, clicking OK to confirm the input file and then OK to run the parser.
6. Select Yes to confiirm perspectice switch.
7. You should see a yellow box saying "Parsing completed successfully" with the parsed input appearing in the bottom panel.

![alt text](images/parsing-complete.png)

### Troubleshooting Steps

As with any generative AI, errors are possible during generation. If Bob creates files with errors or the project does not deploy correctly:

1. Click the **Problems** tab in the bottom of the center panel.
2. Review the list of errors and identify the items related to the project you just generated.
3. Select the errors you want Bob to help fix.
4. Right-click the selected errors and choose **Copy**.
5. Paste the copied errors into Bob.
6. Ask Bob to explain what the errors mean and update the generated files to fix them.
7. After Bob makes changes, review the files, save them, and check the **Problems** tab again.
8. Repeat this process until the remaining items are only warnings or the errors are resolved.

This is often the fastest way to help Bob correct generation issues using the exact toolkit error messages.

## Summary

After Bob completes the generation and testing the parser, you can explore the documentation and files that Bob created in the application:

### ✅ DFDL Schema

- **CSV Parser Definition**: Complete XSD schema with DFDL annotations
  - Field definitions (name, title, phone, email)
  - Delimiter configuration (comma separator)
  - Line terminator handling
  - Character encoding (UTF-8)

- **Format Properties**:
  - separator: ","
  - terminator: "%NL;" (newline)
  - encoding: "UTF-8"
  - lengthKind: "delimited"
  - textTrimKind: "none"

### ✅ Data Model

- **Employee Record Structure**:
  - name: String field
  - title: String field
  - phone: String field with pattern validation
  - email: String field with pattern validation

- **Validation Rules**:
  - Email format validation
  - Phone number format validation
  - Required field checks

### ✅ Sample Data

- **CSV Test File**: Sample employee data with:
  - Header row
  - Multiple data records
  - Various field values
  - Edge cases

### ✅ Documentation

- **README**: Schema explanation and usage
- **Annotations**: Inline documentation in schema
- **Examples**: How to use the schema in message flows

### 🎯 Key Learnings

- DFDL schema structure and syntax
- CSV parsing with DFDL
- Field delimiter configuration
- Data type definitions
- Validation patterns
- Schema reusability

### 📦 Ready to Use

The generated schema can be:

1. Imported into ACE Toolkit
2. Used in message flows with DFDL parser
3. Validated against sample data
4. Extended for additional fields
5. Reused across multiple flows

---

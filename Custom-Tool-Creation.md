By building custom tools, you can automate tasks and extend NetSuite’s capabilities. Custom tool scripts let you define the operations a tool can perform and configure it to work with external AI clients that support the Model Context Protocol (MCP). With custom tools, you can build solutions for data retrieval, process automation, and integration with AI clients. This topic outlines the workflow for developing and deploying custom tools using SuiteScript and the SuiteCloud Development Framework (SDF).

You can also find sample implementations of custom tools in the [MCP-Sample-Tools](https://github.com/oracle-samples/netsuite-suitecloud-samples/tree/main/MCP-Sample-Tools) directory of the [SuiteCloud Project Repository on Oracle Samples GitHub](https://github.com/oracle-samples/netsuite-suitecloud-samples).

Prerequisites for Custom Tools
Before you can start developing custom tools, ensure that you've set up the following prerequisites in your NetSuite account.

Required Tools and Features

Related Help Topic

Enable the necessary features in your NetSuite account:

Server SuiteScript

OAuth 2.0

SuiteCloud Development Framework (SDF)

[Enabling SuiteScript](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/chapter_N2903520.html#subsect_14174037626)

[Enable the OAuth 2.0 Feature](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_157771482304.html)

[SuiteCloud Development Framework Setup](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_4724784139.html)

Set up your preferred SuiteCloud SDK Tools.

Choose a supported IDE and set up the appropriate SuiteCloud plug-in or extension. If you prefer a different IDE, you can use the CLI tools from your terminal.

[SuiteCloud Plug-ins and Extensions](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_156026287422.html)

[SuiteCloud CLIs](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_156026261619.html)

Set up a role to be used with the NetSuite AI Connector Service.

[Required Features and Permissions](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_0714080625.html)

Creating Custom Tools
The following table shows the workflow for creating custom tools in NetSuite:

Procedure

Related Help Topic

Step 1: Create a SuiteCloud project using either a SuiteApp project or an account customization project (ACP).

[SuiteCloud Project Types](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_4706651345.html)

Step 2: Write your custom tool script.

Custom tool scripts don’t have predefined entry points, so you must define all tool entry points in a single script.

[SuiteScript 2.1 Custom Tool Script Type](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/article_1185045525.html)

[SuiteScript 2.1 Custom Tool Script Type Reference](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_0724071739.html)

[SuiteScript 2.1 Custom Tool Script Type Code Samples](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_0724092648.html)

Step 3: Define your tools in a JSON schema file.

Important
The method name and description for each tool help the AI client decide the tool's purpose and when it should be used.

[SuiteScript 2.1 Custom Tool Script Type Reference](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_0724071739.html)

[SuiteScript 2.1 Custom Tool Script Type Code Samples](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_0724092648.html)

Step 4: Create the SDF Object XML for your tool.

In the SDF object XML, set the file paths for the script and schema, configure tool exposure for AI clients, and define the permissions required to view the tool in AI clients.

[Custom Tool Scripts as XML Definitions](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/article_0825085154.html)

[SuiteScript 2.1 Custom Tool Script Type Code Samples](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_0724092648.html)

Step 5: When your tool is ready, deploy the SuiteCloud project to your NetSuite account.

—

Step 6: From your AI Client, connect to the NetSuite AI Connector.

After integration, your external AI client should list the deployed tools from your NetSuite account.

[Connect to NetSuite AI Connector Service](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_0714082142.html)

Step 7: Invoke the tools using natural language prompts.

—

Important
To undeploy a custom tool:

If it's part of a SuiteApp, uninstall the SuiteApp.

If it's part of an ACP, set the exposeto3rdpartyagents attribute to F in the custom tool SDF Object XML, then redeploy the project.<html>

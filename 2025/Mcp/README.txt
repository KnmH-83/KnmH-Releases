KnmH MCP command set
====================
One folder per Revit version (2024, 2025, 2026); the build copies Mcp\<year> to KnmH\Mcp.
RevitMCPCommandSet.dll and RevitMCPSDK.dll come from mcp-servers-for-revit
(https://github.com/mcp-servers-for-revit), MIT License.
  2024: build shipped in ArcheTools 1.8.0 (.NET Framework 4.8, with its System.* and Nice3point dependencies).
  2026: official release v1.0.0, mcp-servers-for-revit-v1.0.0-Revit2026.zip.
Microsoft.CodeAnalysis*.dll (Roslyn 4.8) and System.*.dll are from Microsoft, MIT License.
KnmH.Core (McpHost) loads them from KnmH\Mcp (own load context on .NET 8/10, LoadFrom + resolver on Revit 2024).
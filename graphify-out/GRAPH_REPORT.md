# Graph Report - Understand-Anything  (2026-11-17)

## Corpus Check
- Large corpus: 512 files · ~492,813 words. Semantic extraction will be expensive (many Claude tokens). Consider running on a subfolder.

## Summary
- 3701 nodes · 7816 edges · 181 communities (148 shown, 33 thin omitted)
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 316 edges (avg confidence: 0.82)
- Token cost: 62,800 input · 16,400 output

## Community Hubs (Navigation)
- Large Repo Benchmark Module
- Finalize Incremental Module
- Batch Module
- Registry Module
- Staleness Module
- Extract Import Map Module
- Skill Module
- Nodeinfo Module
- Merge Batch Graphs Module
- Figma Scan Module
- Context Builder Module
- Elk Layout Module
- Fingerprint Module
- Freshness Module
- Compute Batches Module
- Prune Code Lessons Module
- Framework Registry Module
- Swift Extractor Module
- Understand Anything Mcp Module
- Symbol Scopes Module
- Dart Extractor Module
- Typescript Module
- Package Module
- Ignore Generator Module
- Cpp Extractor Module
- Deploy Homepage Module
- Extract Structure Result Module
- 2026 04 09 Module
- Domaingraphview Module
- Store Module
- 2026 03 27 Module
- 2026 05 03 Module
- Package Module
- Prepare Incremental Module
- Parse Knowledge Base Module
- 2026 06 24 Module
- Merge Batch Graphs Module
- Types Module
- Schema Module
- 2026 03 14 Module
- Nav Module
- Large Repo Benchmark Module
- Scala Extractor Module
- Sql Module
- Generate Large Graph Module
- Typescript Extractor Module
- Merge Knowledge Graph Module
- Graph Builder Module
- Themecontext Module
- Ci Module
- Extract Domain Context Module
- Package Module
- Force Layout Module
- Scan Project Module
- Package Module
- Overview Module
- Overview Structural Module
- Session Start Stale Module
- Stalenessbanner Module
- Benchmark Stage Worker Module
- Prepare Incremental Module
- Generate Ignore Module
- Merge Batch Graphs Module
- Codeviewer Module
- Knowledgegraphview Module
- En Module
- Viewer Module
- Embedding Search Module
- Tsconfig App Module
- Merge Subdomain Graphs Module
- Vue Module
- 2026 04 09 Module
- Bug Report Module
- Pnpm Workspace Module
- Package Module
- Merge Batch Graphs Module
- Onboardingoverlay Module
- Package Module
- Spring Module
- Install Module
- Install Module
- Csharp Extractor Module
- Java Extractor Module
- Kotlin Extractor Module
- Tsconfig Module
- Pnpm Workspace Module
- Tsconfig Module
- 2026 05 03 Module
- Package Module
- Normalize Graph Module
- Rust Extractor Module
- Ruby Extractor Module
- Cpp Module
- Prune Code Lessons Module
- Readme Module
- Package Module
- Vite Staleness Module
- Package Module
- Merge Subdomain Graphs Module
- Package Module
- Hero Module
- 2026 03 21 Module
- Feature Request Module
- Question Module
- Platform Table Consistency Module
- Tsconfig Module
- Cpp Extractor Module
- Go Extractor Module
- Tree Sitter Plugin Module
- Language Registry Module
- Swift Extractor Module
- Python Module
- Claude Module
- Overview Module
- Merge Batch Graphs Module
- Merge Batch Graphs Module
- Language Lesson Module
- Layer Detector Module
- Python Extractor Module
- Readme Module
- Symbol Loss Validation Module
- Parse Knowledge Base Module
- Merge Batch Graphs Module
- Merge Batch Graphs Module
- Kotlin Module
- Merge Recover Imports Module
- Contributing Module
- Readme Module
- Package Module
- Large Repo Report Module
- Parse Knowledge Base Module
- Compute Batches Module
- 2026 03 26 Module
- Merge Batch Graphs Module
- Scan Project Module
- Viewer Module
- Package Module
- Package Module
- Dockerfile Module
- Graphql Module
- Javascript Module
- Large Monorepo Module
- 2026 03 14 Module
- Overview Domain Module
- Merge Batch Graphs Module
- Merge Batch Graphs Module
- Protobuf Parser Module
- Package Module
- Fileexplorer Module
- Config Module
- Symbol Scopes Module
- Hero Module
- Tsconfig Module
- Layout Worker Module
- Parse Knowledge Base Module
- Json Schema Module
- Store Navigation Module
- Ruby Module
- 2026 03 14 Module
- 2026 03 15 Module
- 2026 03 29 Module
- Egonex Logo Module
- Package Module
- Merge Batch Graphs Module
- Markdown Module
- 2026 07 17 Module
- Package Module
- Kubernetes Module
- Tsconfig Module
- 2026 03 18 Module
- Favicon Module
- Package Module
- Package Module
- Package Module
- Package Module
- Package Module
- Package Module
- Package Module
- Merge Batch Graphs Module
- Favicon Module

## God Nodes (most connected - your core abstractions)
1. `TreeSitterNode` - 158 edges
2. `StructuralAnalysis` - 156 edges
3. `findChild()` - 83 edges
4. `useDashboardStore` - 60 edges
5. `LanguageConfig` - 56 edges
6. `GraphNode` - 52 edges
7. `_file_node()` - 51 edges
8. `findChildren()` - 47 edges
9. `useI18n()` - 47 edges
10. `AnalyzerPlugin` - 40 edges

## Surprising Connections (you probably didn't know these)
- `Bug Report Issue Template` --semantically_similar_to--> `Contributing Guide`  [INFERRED] [semantically similar]
  .github/ISSUE_TEMPLATE/bug_report.md → CONTRIBUTING.md
- `Feature Request Issue Template` --semantically_similar_to--> `Contributing Guide`  [INFERRED] [semantically similar]
  .github/ISSUE_TEMPLATE/feature_request.md → CONTRIBUTING.md
- `Contributing Guide` --semantically_similar_to--> `Pull Request Template`  [INFERRED] [semantically similar]
  CONTRIBUTING.md → .github/PULL_REQUEST_TEMPLATE.md
- `Symbol-Loss Publication Gate` --conceptually_related_to--> `Incremental Re-analysis of Changed Files`  [INFERRED]
  docs/incremental/symbol-loss-validation.md → README.md
- `Seven-Manifest Version Bump Rule` --conceptually_related_to--> `PR Version-Bump Checklist (five manifests)`  [AMBIGUOUS]
  CLAUDE.md → .github/PULL_REQUEST_TEMPLATE.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Deterministic Structural Substrate (hybrid parser, benchmark harness, incremental gate)** — readme_treesitter_llm_hybrid, docs_benchmarks_large_monorepo_deterministic_harness, docs_benchmarks_large_monorepo_reproducibility_protocol, readme_incremental_update, docs_incremental_symbol_loss_validation_publication_gate [INFERRED 0.85]
- **Incremental Symbol-Loss Deletion Safety Chain** — docs_incremental_source_evidence_audit, docs_incremental_source_evidence_audit_dual_invariants, docs_incremental_source_evidence_audit_ancestry_defect, docs_incremental_source_evidence_audit_scope_tree, docs_incremental_symbol_loss_validation_publication_gate, docs_incremental_symbol_loss_validation_source_identity, docs_incremental_symbol_loss_validation_coverage_adapters, docs_incremental_symbol_loss_validation_unknown_semantics [EXTRACTED 0.95]
- **Localized README Set** — readme, readmes_readme_es_es, readmes_readme_ja_jp, readmes_readme_ko_kr, readmes_readme_ru_ru, readmes_readme_tr_tr, readmes_readme_vi_vn, readmes_readme_zh_cn, readmes_readme_zh_tw, contributing_translation_guidelines [EXTRACTED 1.00]
- **Knowledge Graph Schema Contract Across Phases** — docs_superpowers_plans_2026_03_14_phase1_implementation_knowledge_graph_type_system, docs_superpowers_plans_2026_03_14_phase1_implementation_json_persistence, docs_superpowers_plans_2026_03_14_phase2_implementation_zod_schema_validation, docs_superpowers_plans_2026_03_14_phase2_implementation_fuzzy_search_engine, docs_superpowers_plans_2026_03_14_phase3_implementation_tour_generation_engine [EXTRACTED 0.95]
- **LLM Prompt-Builder + Response-Parser Pattern in Core** — docs_superpowers_plans_2026_03_14_phase1_implementation_llm_prompt_analysis, docs_superpowers_plans_2026_03_14_phase2_implementation_layer_auto_detection, docs_superpowers_plans_2026_03_14_phase3_implementation_tour_generation_engine, docs_superpowers_plans_2026_03_14_phase3_implementation_language_lesson_prompt_builder [INFERRED 0.85]
- **Dashboard Panel Ecosystem Sharing Zustand Store** — docs_superpowers_plans_2026_03_14_phase1_implementation_react_flow_graph_view, docs_superpowers_plans_2026_03_14_phase1_implementation_monaco_code_viewer, docs_superpowers_plans_2026_03_14_phase1_implementation_zustand_dashboard_store, docs_superpowers_plans_2026_03_14_phase2_implementation_dashboard_chat_panel, docs_superpowers_plans_2026_03_14_phase3_implementation_learn_panel [INFERRED 0.85]
- **Phase 4 Advanced Capabilities** — docs_superpowers_plans_2026_03_14_phase4_implementation_advanced_skill_commands, docs_superpowers_plans_2026_03_14_phase4_implementation_plugin_registry, docs_superpowers_plans_2026_03_14_phase4_implementation_semantic_search_engine [EXTRACTED 1.00]
- **Config-Driven Language Analysis Pipeline** — docs_superpowers_plans_2026_03_21_language_agnostic_plan_language_config, docs_superpowers_plans_2026_03_21_language_agnostic_plan_language_registry, docs_superpowers_plans_2026_03_21_language_agnostic_plan_generic_tree_sitter_plugin, docs_superpowers_plans_2026_03_21_language_agnostic_plan_language_prompt_snippets [EXTRACTED 1.00]
- **Dashboard Robustness Pipeline Stages** — docs_superpowers_plans_2026_03_25_dashboard_robustness_impl_sanitizegraph, docs_superpowers_plans_2026_03_25_dashboard_robustness_impl_autofixgraph, docs_superpowers_plans_2026_03_25_dashboard_robustness_impl_permissive_validate, docs_superpowers_plans_2026_03_25_dashboard_robustness_impl_warningbanner [EXTRACTED 1.00]
- **Token Reduction Change Set (C1-C5)** — docs_superpowers_plans_2026_03_27_token_reduction_impl_review_flag_gate, docs_superpowers_plans_2026_03_27_token_reduction_impl_inline_validation_script, docs_superpowers_plans_2026_03_27_token_reduction_impl_import_prescan, docs_superpowers_plans_2026_03_27_token_reduction_impl_batch_import_data, docs_superpowers_plans_2026_03_27_token_reduction_impl_addendum_removal, docs_superpowers_plans_2026_03_27_token_reduction_impl_payload_slimming [EXTRACTED 1.00]
- **Universal File Type Support Layers (core, agents, dashboard)** — docs_superpowers_plans_2026_03_28_understand_anything_extension_impl_node_type_extension, docs_superpowers_plans_2026_03_28_understand_anything_extension_impl_edge_type_extension, docs_superpowers_plans_2026_03_28_understand_anything_extension_impl_language_configs, docs_superpowers_plans_2026_03_28_understand_anything_extension_impl_non_code_parsers, docs_superpowers_plans_2026_03_28_understand_anything_extension_impl_agent_prompt_updates, docs_superpowers_plans_2026_03_28_understand_anything_extension_impl_dashboard_node_visualization [EXTRACTED 1.00]
- **Core KnowledgeGraph Schema Extension Across Feature Plans** — docs_superpowers_plans_2026_04_01_business_domain_knowledge_impl_domain_flow_step_node_types, docs_superpowers_plans_2026_04_01_business_domain_knowledge_impl_domainmeta_interface, docs_superpowers_plans_2026_04_09_understand_knowledge_knowledge_node_types, docs_superpowers_plans_2026_04_09_understand_knowledge_knowledgemeta_interface [INFERRED 0.85]
- **Dashboard Alternate-Mode Rendering (domain / knowledge views)** — docs_superpowers_plans_2026_04_01_business_domain_knowledge_impl_domain_graph_view, docs_superpowers_plans_2026_04_09_understand_knowledge_graph_kind_field, docs_superpowers_plans_2026_04_09_understand_knowledge_knowledge_info_sidebar, docs_superpowers_plans_2026_04_09_understand_knowledge_reading_panel [INFERRED 0.85]
- **Extension of the /understand Skill and Agent Pipeline** — docs_superpowers_plans_2026_04_01_business_domain_knowledge_impl_understand_domain_skill, docs_superpowers_plans_2026_04_09_understand_knowledge_knowledge_agent_pipeline, docs_superpowers_plans_2026_04_10_understandignore_impl_phase_0_5_ignore_review, docs_superpowers_plans_2026_04_15_language_extractors_impl_extract_structure_script [INFERRED 0.75]
- **Two-stage lazy layout pipeline** — docs_superpowers_plans_2026_05_03_graph_layout_scaling_derivecontainers, docs_superpowers_plans_2026_05_03_graph_layout_scaling_aggregatecontaineredges, docs_superpowers_plans_2026_05_03_graph_layout_scaling_applyelklayout, docs_superpowers_plans_2026_05_03_graph_layout_scaling_expandedcontainers, docs_superpowers_plans_2026_05_03_graph_layout_scaling_containerlayoutcache, docs_superpowers_plans_2026_05_03_graph_layout_scaling_two_stage_lazy_layout [EXTRACTED 1.00]
- **ELK layout input repair and issue reporting** — docs_superpowers_plans_2026_05_03_graph_layout_scaling_repairelkinput, docs_superpowers_plans_2026_05_03_graph_layout_scaling_applyelklayout, docs_superpowers_plans_2026_05_03_graph_layout_scaling_layout_issue_banner [EXTRACTED 1.00]
- **Import/Neighbor Context Computed Once and Sliced Per Batch** — docs_superpowers_specs_2026_03_27_token_reduction_design_import_map_preresolution, docs_superpowers_plans_2026_05_24_semantic_batching_and_output_chunking_impl_batch_import_data, docs_superpowers_plans_2026_05_24_semantic_batching_and_output_chunking_impl_neighbor_map, understand_anything_plugin_skills_understand_compute_batches [INFERRED 0.85]
- **Degrade Instead of Fail: Skipped/LLM-Only Paths** — docs_superpowers_specs_2026_03_21_language_agnostic_design_graceful_degradation, docs_superpowers_plans_2026_07_17_benchmark_unsupported_outcomes_capability_aware_outcomes, docs_superpowers_plans_2026_07_17_benchmark_unsupported_outcomes_unsupported_vs_failed_semantics [INFERRED 0.85]
- **Accent/Theme Token System Shared by Dashboard and Homepage** — docs_superpowers_specs_2026_03_26_theme_system_design_theme_preset_system, docs_superpowers_specs_2026_03_26_theme_system_design_accent_swatch_customization, docs_superpowers_specs_2026_03_26_theme_system_design_theme_engine, docs_superpowers_specs_2026_03_15_homepage_design_visual_design_system [INFERRED 0.75]
- **Multiple graph kind modes sharing one KnowledgeGraph schema** — docs_superpowers_specs_2026_04_09_understand_knowledge_design_knowledge_kind_flag, docs_superpowers_specs_2026_06_24_understand_figma_foundation_design_design_kind_flag, docs_superpowers_specs_2026_04_01_business_domain_knowledge_design_domain_graph [INFERRED 0.85]
- **Agents honoring the shared $LANGUAGE_DIRECTIVE** — understand_anything_plugin_agents_file_analyzer_file_analyzer, understand_anything_plugin_agents_architecture_analyzer_architecture_analyzer, understand_anything_plugin_agents_tour_builder_tour_builder, docs_superpowers_specs_2026_06_03_language_auto_detection_design_language_auto_detection_design [INFERRED 0.85]
- **Deterministic script phase followed by LLM semantic phase** — understand_anything_plugin_agents_architecture_analyzer_architecture_analyzer, understand_anything_plugin_agents_tour_builder_tour_builder, understand_anything_plugin_agents_graph_reviewer_graph_reviewer, understand_anything_plugin_agents_project_scanner_project_scanner, understand_anything_plugin_agents_file_analyzer_file_analyzer [INFERRED 0.85]
- **Framework Addenda Injected into Analyzer Prompts** — understand_anything_plugin_skills_understand_skill_framework_addendum_injection, understand_anything_plugin_skills_understand_frameworks_django_document, understand_anything_plugin_skills_understand_frameworks_express_document, understand_anything_plugin_skills_understand_frameworks_fastapi_document, understand_anything_plugin_skills_understand_frameworks_flask_document, understand_anything_plugin_skills_understand_frameworks_gin_document, understand_anything_plugin_skills_understand_frameworks_nextjs_document, understand_anything_plugin_skills_understand_frameworks_rails_document [EXTRACTED 1.00]
- **Shared Data Directory Resolution Convention** — understand_anything_plugin_skills_understand_chat_skill_ua_dir_resolution, understand_anything_plugin_skills_understand_skill_document, understand_anything_plugin_skills_understand_domain_skill_document, understand_anything_plugin_skills_understand_knowledge_skill_document, understand_anything_plugin_hooks_auto_update_prompt_document [INFERRED 0.95]
- **Graph Freshness Gate Before Using Graph-Derived Context** — understand_anything_plugin_skills_understand_chat_skill_graph_freshness_check, understand_anything_plugin_skills_understand_chat_skill_document, understand_anything_plugin_skills_understand_diff_skill_document, understand_anything_plugin_skills_understand_explain_skill_document, understand_anything_plugin_skills_understand_onboard_skill_document, understand_anything_plugin_skills_understand_domain_skill_document [INFERRED 0.95]
- **Constructor Dependency Injection Pattern Across Framework Docs** — understand_anything_plugin_skills_understand_frameworks_spring_constructor_injection, understand_anything_plugin_skills_understand_languages_csharp_di, understand_anything_plugin_skills_understand_languages_php_di, understand_anything_plugin_skills_understand_languages_java_annotations [INFERRED 0.85]
- **Auto-Generated Immutable Data Carriers Across Languages** — understand_anything_plugin_skills_understand_languages_csharp_records, understand_anything_plugin_skills_understand_languages_java_records, understand_anything_plugin_skills_understand_languages_scala_case_classes, understand_anything_plugin_skills_understand_languages_python_dataclasses [INFERRED 0.85]
- **Component Frameworks: Shared Stateful Logic and Deep Dependency Passing** — understand_anything_plugin_skills_understand_frameworks_react_custom_hooks, understand_anything_plugin_skills_understand_frameworks_react_context_pattern, understand_anything_plugin_skills_understand_frameworks_vue_composition_api, understand_anything_plugin_skills_understand_frameworks_vue_provide_inject [INFERRED 0.85]
- **Per-Language Extraction Prompt Snippets** — understand_anything_plugin_skills_understand_languages_sql, understand_anything_plugin_skills_understand_languages_swift, understand_anything_plugin_skills_understand_languages_terraform, understand_anything_plugin_skills_understand_languages_typescript, understand_anything_plugin_skills_understand_languages_yaml [INFERRED 0.85]
- **Localized Output Guideline Files** — understand_anything_plugin_skills_understand_locales_en, understand_anything_plugin_skills_understand_locales_ja, understand_anything_plugin_skills_understand_locales_ko, understand_anything_plugin_skills_understand_locales_ru, understand_anything_plugin_skills_understand_locales_vi, understand_anything_plugin_skills_understand_locales_zhtw, understand_anything_plugin_skills_understand_locales_zh [INFERRED 0.85]
- **TypeScript Type-Level Programming** — understand_anything_plugin_skills_understand_languages_typescript_mapped_types, understand_anything_plugin_skills_understand_languages_typescript_conditional_types, understand_anything_plugin_skills_understand_languages_typescript_template_literal_types, understand_anything_plugin_skills_understand_languages_typescript_utility_types [INFERRED 0.75]
- **Scan → Map → Teach Pipeline** — assets_hero_scan_stage, assets_hero_map_stage, assets_hero_teach_stage [EXTRACTED 1.00]
- **Guided Tour Outputs: Code Structure, Business Logic, Knowledge Base** — assets_hero_code_structure_view, assets_hero_business_logic_view, assets_hero_knowledge_base_view [EXTRACTED 1.00]
- **Capability Chips: Guided Tours, Semantic Search, Diff Impact, Layer View** — assets_hero_guided_tours, assets_hero_semantic_search, assets_hero_diff_impact, assets_hero_layer_view [EXTRACTED 1.00]
- **Overview Persona Surface (canvas + legend + search + sidebar)** — assets_overview_knowledge_graph_canvas, assets_overview_layer_legend, assets_overview_search_bar, assets_overview_project_overview_sidebar, assets_overview_persona_switcher [INFERRED 0.95]
- **Layer-Based Graph Visualization (legend, containers, node metadata, edges)** — assets_overview_layer_legend, assets_overview_layer_group_containers, assets_overview_complexity_badges, assets_overview_dependency_edge_labels [INFERRED 0.85]
- **Egonex Logo Brand Identity Lockup** — homepage_public_assets_egonexai_egonex_logo, homepage_public_assets_egonexai_egonex_logo_puzzle_piece_mascot, homepage_public_assets_egonexai_egonex_logo_circular_badge, homepage_public_assets_egonexai_egonex_logo_violet_brand_palette [INFERRED 0.85]
- **Codebase-to-Knowledge-Graph Hero Narrative** — homepage_public_images_hero, homepage_public_images_hero_tangled_file_graph, homepage_public_images_hero_layered_knowledge_graph, homepage_public_images_hero_interactive_graph_value_prop [INFERRED 0.85]
- **Tour-Driven Graph Exploration** — homepage_public_images_overview_domain_understand_anything_dashboard, homepage_public_images_overview_domain_domain_view, homepage_public_images_overview_domain_tour_panel, homepage_public_images_overview_domain_frontend_entry_point, homepage_public_images_overview_domain_microservices_demo_graph [INFERRED 0.85]
- **Structural Domain Graph Canvas (layer cards rendered in React Flow)** — homepage_public_images_overview_structural_react_flow_canvas, homepage_public_images_overview_structural_structural_view, homepage_public_images_overview_structural_layer_clustering, homepage_public_images_overview_structural_domain_selector [INFERRED 0.85]
- **microservices-demo Structural Layer Cards** — homepage_public_images_overview_structural_frontend_service, homepage_public_images_overview_structural_backend_microservices, homepage_public_images_overview_structural_api_contracts, homepage_public_images_overview_structural_kubernetes_deployment, homepage_public_images_overview_structural_cloud_infrastructure, homepage_public_images_overview_structural_cicd_github, homepage_public_images_overview_structural_load_testing, homepage_public_images_overview_structural_documentation [EXTRACTED 1.00]
- **Project Overview Sidebar Statistics Panels** — homepage_public_images_overview_structural_project_overview_panel, homepage_public_images_overview_structural_file_type_breakdown, homepage_public_images_overview_structural_language_facets, homepage_public_images_overview_structural_framework_facets, homepage_public_images_overview_structural_node_type_distribution [EXTRACTED 1.00]
- **Core Analysis Engine Layer (index barrel, search, embedding search, staleness, plugin registry/discovery, tree-sitter plugin, types)** — homepage_public_images_overview_core_index_ts, homepage_public_images_overview_search_ts, homepage_public_images_overview_embedding_search_ts, homepage_public_images_overview_staleness_ts, homepage_public_images_overview_plugins_registry_ts, homepage_public_images_overview_plugins_discovery_ts, homepage_public_images_overview_plugins_tree_sitter_ts, homepage_public_images_overview_types_ts [INFERRED 0.95]
- **Skill / Command Layer: diff re-analysis and chat context building flow** — homepage_public_images_overview_skill_index_ts, homepage_public_images_overview_llm_analyzer_ts, homepage_public_images_overview_understand_chat_ts, homepage_public_images_overview_context_builders_ts, homepage_public_images_overview_diff_analyzers_ts, homepage_public_images_overview_onboard_builders_ts, homepage_public_images_overview_explain_builders_ts [INFERRED 0.90]
- **Dashboard UI Layer controls: layer filtering, graph stats, persona switch, guided tour** — homepage_public_images_overview_layers_filter, homepage_public_images_overview_graph_stats_panel, homepage_public_images_overview_personaselector_tsx, homepage_public_images_overview_projectoverview_tsx, homepage_public_images_overview_guided_tour_action [EXTRACTED 1.00]

## Communities (181 total, 33 thin omitted)

### Community 0 - "Large Repo Benchmark Harness"
Cohesion: 0.05
Nodes (77): main(), addRootAliases(), aggregateStructureResources(), aggregateStructureSummaries(), BATCH_SCRIPT, BenchmarkArtifactCleanupError, BenchmarkReportWriteError, BenchmarkStageError (+69 more)

### Community 1 - "Incremental Extraction Tests"
Cohesion: 0.05
Nodes (74): compare(), graph(), parse(), classify(), installers, matrix, oldSource, shells (+66 more)

### Community 2 - "Language Config Registry"
Cohesion: 0.05
Nodes (38): batchConfig, cConfig, cppConfig, csharpConfig, cssConfig, csvConfig, dartConfig, dockerComposeConfig (+30 more)

### Community 3 - "Non-Code File Parsers"
Cohesion: 0.07
Nodes (20): DockerfileParser, EnvParser, GraphQLParser, registerAllParsers(), JSONConfigParser, stripJsoncSyntax(), MakefileParser, MarkdownParser (+12 more)

### Community 4 - "Graph Staleness Detection"
Cohesion: 0.06
Nodes (51): createProjectGitSnapshot(), evaluateGraphFreshness(), getChangedFiles(), getGraphFreshness(), getGraphFreshnessBatch(), GitCommandError, GraphFreshnessInput, GraphFreshnessRelation (+43 more)

### Community 5 - "Import Map Resolution"
Cohesion: 0.08
Nodes (61): addSwiftModuleFile(), applyTsAlias(), buildPackageIndex(), buildResolutionContext(), buildSuffixIndex(), buildSwiftModuleIndex(), comparePaths(), compareScalaPackageMembers() (+53 more)

### Community 6 - "Understand Skill Docs"
Cohesion: 0.05
Nodes (54): Auto-Update Knowledge Graph Prompt (Hook-Triggered), Incremental Plan Action Gate (SKIP / PARTIAL_UPDATE / ARCHITECTURE_UPDATE / FULL_UPDATE), Code-Lesson Publication and Pruning Rules, Symbol-Loss Gate with One Targeted Retry, Dashboard Vite HTML Entry, React Mount Root and Main Module Script, @understand-anything/mcp Stdio Server README, Project Resolution Order (projectPath -> DEVIN_PROJECT_DIR -> cwd) (+46 more)

### Community 7 - "Dashboard Graph Components"
Cohesion: 0.09
Nodes (44): DashboardContent(), LearnPanel, DiffToggle(), DomainGraphView(), FilterPanel(), GraphView(), KnowledgeGraphView(), LayerLegend() (+36 more)

### Community 8 - "Batch Graph Merge Scripts"
Cohesion: 0.07
Nodes (25): _add_unique(), _basename(), batch_sort_key(), build_whole_file_node_index(), classify_id_fix(), _ensure_tested_tag(), _file_node_path(), is_test_path() (+17 more)

### Community 9 - "Figma Document Scanning"
Cohesion: 0.07
Nodes (32): mkNode(), parseDocument(), collectInstances(), handlePageChild(), extractTokens(), walk(), slug(), STYLE_KIND (+24 more)

### Community 10 - "Context Builders and Search"
Cohesion: 0.09
Nodes (32): DesignAnalysis, DS_TYPES, mergeDesignGraph(), manifest, project, SearchEngine, GraphEdge, GraphNode (+24 more)

### Community 11 - "Graph View Layout"
Cohesion: 0.08
Nodes (45): GraphIssue, Breadcrumb(), DomainGraphViewInner(), buildCustomFlowNode(), EMPTY_TOPOLOGY, GraphViewInner(), LayerDetailTopology, NODE_TYPE_TO_CATEGORY (+37 more)

### Community 12 - "LLM Analyzer Prompts"
Cohesion: 0.09
Nodes (36): buildFileAnalysisPrompt(), buildProjectSummaryPrompt(), extractJson(), LLMFileAnalysis, LLMProjectSummary, parseFileAnalysisResponse(), parseProjectSummaryResponse(), VALID_COMPLEXITIES (+28 more)

### Community 13 - "Dashboard App Shell"
Cohesion: 0.08
Nodes (37): App(), Dashboard(), dataUrl(), KeyboardShortcutsHelp, PathFinderModal, resolveInitialToken(), shouldShowOnboarding(), SidebarTab (+29 more)

### Community 14 - "Semantic Batching Plan"
Cohesion: 0.08
Nodes (33): Semantic Batching and Output Chunking Implementation Plan, batchImportData, neighborMap Cross-Batch Context, Semantic Batching (Phase 1.5 Louvain community detection), Multi-Platform Skill Support Simplified Design, Multi-Platform Skill Support (Codex/OpenCode/OpenClaw/Cursor), AI-Driven Platform INSTALL.md Files, Skill-Colocated Prompt Templates (+25 more)

### Community 15 - "Auto-Update Hook Tests"
Cohesion: 0.05
Nodes (22): __dirname, hooksConfig, hookScript, repoRoot, __dirname, SCRIPT, __dirname, SCRIPT (+14 more)

### Community 16 - "Framework Registry"
Cohesion: 0.12
Nodes (20): builtinLanguageConfigs, FrameworkRegistry, djangoConfig, expressConfig, fastapiConfig, flaskConfig, ginConfig, builtinFrameworkConfigs (+12 more)

### Community 17 - "Swift Extractor Helpers"
Cohesion: 0.15
Nodes (25): childrenForFieldName(), collectDescendants(), containerBaseName(), declarationKind(), extractAssociatedTypeName(), extractCallableName(), extractEnumCaseNames(), extractParams() (+17 more)

### Community 18 - "Fingerprint Persistence Store"
Cohesion: 0.09
Nodes (33): FingerprintStore, DEFAULT_CONFIG, ensureDir(), loadConfig(), loadDomainGraph(), loadFingerprints(), loadGraph(), loadMeta() (+25 more)

### Community 19 - "Symbol AST Utilities"
Cohesion: 0.11
Nodes (38): classExpression(), declarationKey(), declarationName(), identifier(), literal(), unescaped(), unwrap(), COVERAGE_LANGUAGES (+30 more)

### Community 20 - "Dart Extractor"
Cohesion: 0.13
Nodes (16): findChild(), collectClassBody(), constructorName(), DartExtractor, extractFunctionName(), extractParamName(), extractParams(), extractReturnType() (+8 more)

### Community 21 - "Swift Language Guidance"
Cohesion: 0.08
Nodes (41): Swift Language Prompt Snippet, Actors and Structured Concurrency, Closures, Enums with Associated Values, Extensions, Swift Generics with where Clauses, Optionals and Optional Chaining, Property Wrappers (@State/@Binding/@Published) (+33 more)

### Community 22 - "Workspace Package Manifest"
Cohesion: 0.06
Nodes (38): bugs, url, description, devDependencies, ajv@8.17.1, eslint@^9.0.0, @eslint/js@^9.0.0, globals@^17.6.0 (+30 more)

### Community 23 - "Skill Freshness Contract"
Cohesion: 0.07
Nodes (25): ignore, __dirname, graphConsumerSkills, repoRoot, requiredFreshnessInstructions, __dirname, repoRoot, createIgnoreFilter() (+17 more)

### Community 24 - "Cpp Extractor Module 24"
Cohesion: 0.06
Nodes (14): web-tree-sitter, web-tree-sitter@^0.26.6, require, require, require, require, require, require (+6 more)

### Community 25 - "Workflows Area"
Cohesion: 0.05
Nodes (38): runs-on, steps, concurrency, cancel-in-progress, group, environment, needs, runs-on (+30 more)

### Community 26 - "Extract Structure Result Module"
Cohesion: 0.08
Nodes (27): analysisWithEntry(), analyzeFileFull(), analyzeStructuralOutput(), MALFORMED_STRUCTURE_ENTRIES, OPTIONAL_STRUCTURE_ARRAY_FIELDS, REQUIRED_STRUCTURE_ARRAY_FIELDS, VALID_BOUNDARY_ANALYSES, VALID_STRUCTURE_ENTRIES (+19 more)

### Community 27 - "2026 04 09 Module"
Cohesion: 0.08
Nodes (33): domain-analyzer Agent, contains_flow / flow_step / cross_domain Edge Types, domain/flow/step Node Types, Separate domain-graph.json File, DomainGraphView Component, DomainMeta Interface, Business Domain Knowledge Extraction Implementation Plan, /understand-domain Skill (+25 more)

### Community 28 - "Domaingraphview Module"
Cohesion: 0.10
Nodes (28): react, @xyflow/react, ContainerFlowNode, ContainerNode, ContainerNodeComponent(), ContainerNodeData, DomainClusterData, DomainClusterFlowNode (+20 more)

### Community 29 - "Store Module"
Cohesion: 0.10
Nodes (26): downloadBlob(), escapeXml(), ExportMenu(), ALL_COMPLEXITIES, ALL_EDGE_CATEGORIES, ALL_NODE_TYPES, buildGraphIndexes(), Complexity (+18 more)

### Community 30 - "2026 03 27 Module"
Cohesion: 0.10
Nodes (32): autoFixGraph (Tier 2 Tracked Auto-Fixes), GraphIssue Type, Permissive validateGraph (Tier 3 and Tier 4), Dashboard Robustness Implementation Plan, sanitizeGraph (Tier 1 Silent Fixes), WarningBanner Component, Dashboard Robustness Design: Permissive Graph Loading, Four-Tier Robustness Pipeline (+24 more)

### Community 31 - "2026 05 03 Module"
Cohesion: 0.08
Nodes (32): Business Domain Knowledge Extraction Design, Domain Graph (domain-graph.json), Three-Level Domain Hierarchy, IgnoreFilter Module, Starter .understandignore Generator, .understandignore Design, Container Edge Aggregation, deriveContainers (folder + Louvain fallback) (+24 more)

### Community 32 - "Json Module"
Cohesion: 0.08
Nodes (33): d3-force, devlop, elkjs, graphology-types, hast-util-to-jsx-runtime, prism-react-renderer, react-dom, react-markdown (+25 more)

### Community 33 - "Prepare Incremental Module"
Cohesion: 0.13
Nodes (32): analyzeInventoryChanges(), atomicWriteJson(), buildCurrentFingerprints(), clearIncrementalScratch(), comparePaths(), contentOnlyFingerprint(), __dirname, GENERATED_ROOTS (+24 more)

### Community 34 - "Knowledge Area 34"
Cohesion: 0.10
Nodes (15): build_name_to_stem_map(), detect_format(), extract_code_blocks(), extract_first_paragraph(), extract_frontmatter(), extract_h1(), extract_headings(), extract_wikilinks() (+7 more)

### Community 35 - "2026 06 24 Module"
Cohesion: 0.09
Nodes (28): Conversation-Language Auto-Detection Implementation Plan, First-Run Non-English Confirmation Gate, /understand-figma Foundation Implementation Plan, design-analyzer Agent, kind:"design" Knowledge Graph, extractTokens, FigmaApiSource, Figma File-Version Incremental Skip (+20 more)

### Community 37 - "Edgeaggregation Module"
Cohesion: 0.09
Nodes (23): buildTourGenerationPrompt(), generateHeuristicTour(), parseTourGenerationResponse(), sampleGraph, CodeLessonFile, DomainMeta, EdgeType, KnowledgeMeta (+15 more)

### Community 38 - "Schema Module"
Cohesion: 0.08
Nodes (27): autoFixGraph(), buildErrors(), buildInvalidCollectionIssue(), COMPLEXITY_ALIASES, DESIGN_EDGE_TYPE_ALIASES, DESIGN_NODE_TYPE_ALIASES, DIRECTION_ALIASES, DomainMetaSchema (+19 more)

### Community 39 - "2026 03 14 Module 39"
Cohesion: 0.09
Nodes (28): Four Panel Workspace Layout, GraphBuilder, Knowledge Graph JSON Persistence, Knowledge Graph Type System, LLM Prompt and Response Parsing Module, Monaco Code Viewer Panel, pnpm Monorepo Scaffold, React Flow Graph View Panel (+20 more)

### Community 40 - "Layouts Area"
Cohesion: 0.06
Nodes (19): features, configuredMotherSiteUrl, currentYear, btn, snippet, configuredMotherSiteUrl, desktopQuery, header (+11 more)

### Community 41 - "Benchmark Area 41"
Cohesion: 0.09
Nodes (25): aggregateStageWarnings(), createBoundedByteCollector(), createStderrInspector(), classifyProbe(), finishLine(), processFragment(), processText(), runNodeStage() (+17 more)

### Community 42 - "Scala Extractor Module"
Cohesion: 0.18
Nodes (13): collectClassParameterProperties(), extractAccessModifier(), extractDeclarationName(), extractFieldName(), extractParams(), extractReturnType(), FIELD_DEFINITION_KINDS, FUNCTION_DEFINITION_KINDS (+5 more)

### Community 43 - "Sql Module"
Cohesion: 0.10
Nodes (31): SQL Language Prompt Snippet, Constraints (NOT NULL/UNIQUE/CHECK/DEFAULT), DDL (Data Definition Language), DML (Data Manipulation Language), Foreign Keys, Indexes, Migrations, Normalization (1NF/2NF/3NF) (+23 more)

### Community 44 - "Generate Large Module"
Cohesion: 0.09
Nodes (26): applyMessy(), args, complexities, edgeCount, edges, edgeTypes, frameworks, generateEdges() (+18 more)

### Community 45 - "Typescript Extractor Module"
Cohesion: 0.18
Nodes (12): getStringValue(), hasChildOfType(), traverse(), extractInvocationName(), ATTR_METHODS, IMPORT_METHODS, LanguageExtractor, extractImportSpecifiers() (+4 more)

### Community 46 - "Knowledge Area"
Cohesion: 0.12
Nodes (8): _load(), _find_markdown_case_insensitive(), main(), merge(), normalize_edge_type(), normalize_entity_name(), normalize_node_type(), resolve_ua_dir()

### Community 47 - "Parsers Area"
Cohesion: 0.13
Nodes (10): FileAnalysisMeta, FileMeta, GraphBuilder, KIND_TO_NODE_TYPE, NonCodeFileAnalysisMeta, NonCodeFileMeta, EndpointInfo, ResourceInfo (+2 more)

### Community 48 - "Themes Area"
Cohesion: 0.21
Nodes (21): DARK_ACCENT_SWATCHES, getAccent(), getPreset(), LIGHT_ACCENT_SWATCHES, PRESETS, applyTheme(), deriveFromAccent(), hexToRgb() (+13 more)

### Community 49 - "Workflows Area 49"
Cohesion: 0.08
Nodes (24): runs-on, steps, strategy, concurrency, cancel-in-progress, group, jobs, ci (+16 more)

### Community 50 - "Domain Area"
Cohesion: 0.15
Nodes (10): detect_entry_points(), extract_file_signatures(), extract_metadata(), is_ignored(), main(), parse_gitignore(), resolve_ua_dir(), scan_file_tree() (+2 more)

### Community 51 - "Anything Plugin Json Module"
Cohesion: 0.10
Nodes (24): dependencies, graphology@~0.26.0, graphology-communities-louvain@^2.0.2, @understand-anything/core@workspace:*, devDependencies, @types/node@^22.0.0, typescript@^5.7.0, vitest@^3.1.0 (+16 more)

### Community 52 - "Force Layout Module"
Cohesion: 0.15
Nodes (17): PreparedLayout, createFallbackGrid(), ForceLayoutCancelledError, ForceLayoutTask, ForceLayoutWorker, startForceLayoutTask(), computeForceLayout(), ForceLayoutEdge (+9 more)

### Community 53 - "Scan Project Module 53"
Cohesion: 0.14
Nodes (23): buildDefaultsOnlyFilter(), CATEGORY_BY_EXT, compareStableStrings(), CONTENT_DIGEST_DOMAIN, detectCategory(), detectLanguage(), __dirname, dotfileKey() (+15 more)

### Community 54 - "Json Module 54"
Cohesion: 0.10
Nodes (23): @modelcontextprotocol/sdk, @understand-anything/skill, bin, understand-anything-mcp, dependencies, @modelcontextprotocol/sdk@1.29.0, @understand-anything/core@workspace:*, @understand-anything/skill@workspace:* (+15 more)

### Community 55 - "Overview Module 55"
Cohesion: 0.15
Nodes (23): Understand Anything Dashboard Overview Screenshot, context-builders.ts (builds ChatContext from a KnowledgeGraph by fuzzy matching on file paths, symbols and concepts), core index.ts (barrel entry point re-exporting the public package API), diff-analyzers.ts (maps git-diff changed file paths to knowledge graph nodes, identifies impacted analysis), embedding-search.ts (optional TF-IDF and embedding-based semantic search over graph nodes), explain-builders.ts (builds ExplainContext for a specific file or function), Graph Stats Panel (94 nodes, 175 edges, 7 layers, 3 types), Start Guided Tour Action (+15 more)

### Community 56 - "Overview Structural Module"
Cohesion: 0.15
Nodes (23): Overview-Structural Dashboard Screenshot (GIF), API Contracts Card, Backend Microservices Card, CI/CD and GitHub Card, Cloud Infrastructure Card, Documentation Card, Domain Selector (Domain/CODE/CONFIG/DOCS/INFRA/DATA), Export Graph Action (+15 more)

### Community 57 - "Session Start Stale Module"
Cohesion: 0.12
Nodes (18): __dirname, git(), hookScript, repoRoot, runHook(), commit(), git(), makeRepo() (+10 more)

### Community 58 - "Stalenessbanner Module"
Cohesion: 0.15
Nodes (20): Props, buildFreshnessBanner(), changedFilesSentence(), dirtySummary(), FreshnessBannerContent, GraphEntry, graphLabel(), GraphName (+12 more)

### Community 59 - "Benchmark Stage Worker Module"
Cohesion: 0.12
Nodes (17): ImportedHelperExitError, metrics, resolvedScript, [scriptPath, ...scriptArgs], STAGE_METRICS_PREFIX, startedAt, usageAfter, usageBefore (+9 more)

### Community 60 - "Prepare Incremental Module 60"
Cohesion: 0.15
Nodes (21): buildBaseline(), commit(), __dirname, finalizeScript, fingerprintScript, git(), importScript, mergeScript (+13 more)

### Community 61 - "Generate Ignore Module"
Cohesion: 0.11
Nodes (14): analyzer, __dirname, hook, skill, autoUpdateEnabled(), findDataDir(), main(), readStdin() (+6 more)

### Community 63 - "Codeviewer Module"
Cohesion: 0.16
Nodes (18): CodeLessons, CodeLessonSection, CodeViewer, CodeViewer(), CodeViewerProps, fallbackLanguage(), fetchCodeLessons(), fileContentUrl() (+10 more)

### Community 64 - "Knowledgegraphview Module"
Cohesion: 0.13
Nodes (17): complexityColors, CustomFlowNode, CustomNode, CustomNodeComponent(), CustomNodeData, typeColors, typeTextColors, createForceLayoutWorker() (+9 more)

### Community 65 - "Contexts Area"
Cohesion: 0.15
Nodes (12): I18nProvider(), en, getLocale(), locales, resolveLocaleKey(), ja, ko, ru (+4 more)

### Community 66 - "Bin Area"
Cohesion: 0.15
Nodes (18): args, CONTENT_TYPES, detectLanguage(), DIST_DIR, graphDir, graphFilePathSet(), listen(), normalizeGraphPath() (+10 more)

### Community 67 - "Embedding Search Module"
Cohesion: 0.13
Nodes (10): cosineSimilarity(), cosineSimilarityWithQueryMag(), SemanticSearchEngine, SemanticSearchOptions, FUSE_OPTIONS, SearchOptions, SearchResult, embeddings (+2 more)

### Community 68 - "Tsconfig Module 68"
Cohesion: 0.10
Nodes (19): compilerOptions, allowImportingTsExtensions, isolatedModules, jsx, lib, module, moduleDetection, moduleResolution (+11 more)

### Community 69 - "Merge Subdomain Graphs Module 69"
Cohesion: 0.20
Nodes (7): load_graph(), load_pending_structural_edges(), main(), merge_graphs(), _num(), resolve_ua_dir(), write_merge_report()

### Community 70 - "Vue Module"
Cohesion: 0.12
Nodes (15): Context Provider/Consumer Edge Pattern, React Framework Addendum, Vue Framework Addendum, Vue Router Navigation Guards, Pinia for State Management, Provide/Inject for Deep Dependency Passing, Single-File Components, Cascade Layers (+7 more)

### Community 71 - "2026 04 09 Module 71"
Cohesion: 0.16
Nodes (17): PKM Format Auto-Detection, Graph-Level kind Flag, Knowledge Agent Pipeline, Reading Mode Panel, /understand-knowledge Personal Knowledge Base Design, kind: design Graph, Figma Ingestion & Structure Foundation Design, Figma Roadmap B - C - D - E (+9 more)

### Community 72 - "Bug Report Module"
Cohesion: 0.11
Nodes (17): description, label, multiple, options, placeholder, render, value, body (+9 more)

### Community 73 - "Pnpm Workspace Module"
Cohesion: 0.11
Nodes (17): allowBuilds, esbuild, sharp, tree-sitter-c, tree-sitter-c-sharp, tree-sitter-cpp, tree-sitter-go, @tree-sitter-grammars/tree-sitter-kotlin (+9 more)

### Community 74 - "Dependencies Module"
Cohesion: 0.11
Nodes (18): fuse.js, tree-sitter-c-sharp, @tree-sitter-grammars/tree-sitter-kotlin, tree-sitter-java, tree-sitter-python, tree-sitter-scala, @understand-anything/tree-sitter-swift-wasm, yaml (+10 more)

### Community 76 - "Onboardingoverlay Module"
Cohesion: 0.11
Nodes (17): OnboardingOverlay, bodyStyle, btnGhostStyle, btnPrimaryStyle, btnRowStyle, btnStyle, cardStyle, dotProgressStyle (+9 more)

### Community 77 - "Viewer Json Module"
Cohesion: 0.11
Nodes (17): bin, understand-anything-viewer, description, engines, node, files, license, name (+9 more)

### Community 78 - "Spring Module"
Cohesion: 0.13
Nodes (16): React Architectural Layers, AOP for Cross-Cutting Concerns, Spring Boot Framework Addendum, JPA Entity Lifecycle, Spring Security Filter Chain, C++ Templates, Built-in ASP.NET Core Dependency Injection, Java Annotations (+8 more)

### Community 79 - "Install Module"
Cohesion: 0.24
Nodes (13): ConvertTo-FileUri(), Get-SkillNames(), Get-SkillsRoot(), New-Junction(), Clone-Or-Update(), Cmd-Install(), Cmd-Uninstall(), Link-Plugin-Root() (+5 more)

### Community 80 - "Install Module 80"
Cohesion: 0.24
Nodes (16): list_skills(), main(), platform_ids(), platforms_table(), install.sh script, clone_or_update(), cmd_install(), cmd_uninstall() (+8 more)

### Community 81 - "Csharp Extractor Module"
Cohesion: 0.25
Nodes (6): CSharpExtractor, extractParams(), extractReturnType(), extractUsingSource(), hasModifier(), lastComponent()

### Community 82 - "Java Extractor Module"
Cohesion: 0.25
Nodes (6): extractParams(), extractReturnType(), extractScopedIdentifierPath(), hasModifier(), JavaExtractor, lastComponent()

### Community 83 - "Kotlin Extractor Module"
Cohesion: 0.29
Nodes (9): collectClassBody(), collectPrimaryConstructorProperties(), extractDeclarationName(), extractParams(), extractPropertyName(), extractReturnType(), extractVisibility(), isExported() (+1 more)

### Community 84 - "Tsconfig Module 84"
Cohesion: 0.12
Nodes (16): compilerOptions, declaration, declarationMap, esModuleInterop, forceConsistentCasingInFileNames, lib, module, moduleResolution (+8 more)

### Community 85 - "Pnpm Workspace Module 85"
Cohesion: 0.12
Nodes (16): allowBuilds, esbuild, tree-sitter-c, tree-sitter-c-sharp, tree-sitter-cpp, tree-sitter-go, @tree-sitter-grammars/tree-sitter-kotlin, tree-sitter-java (+8 more)

### Community 86 - "Tsconfig Module 86"
Cohesion: 0.12
Nodes (16): compilerOptions, declaration, declarationMap, esModuleInterop, forceConsistentCasingInFileNames, lib, module, moduleResolution (+8 more)

### Community 87 - "2026 05 03 Module 87"
Cohesion: 0.26
Nodes (14): Graph Layout Scaling Implementation Plan, aggregateContainerEdges, applyElkLayout, Auto-expand triggers (zoom, focus, tour), containerLayoutCache, ContainerNode, deriveContainers, detectCommunities (Louvain fallback) (+6 more)

### Community 88 - "Exports Module"
Cohesion: 0.12
Nodes (16): exports, ./figma, ./languages, ./schema, ./search, ./types, default, types (+8 more)

### Community 89 - "Normalize Module"
Cohesion: 0.19
Nodes (13): COMPLEXITY_STRING_MAP, DroppedEdge, inferTypeFromId(), NormalizationStats, normalizeBatchOutput(), NormalizeBatchResult, normalizeComplexity(), normalizeNodeId() (+5 more)

### Community 90 - "Rust Extractor Module"
Cohesion: 0.30
Nodes (6): findChildren(), extractParams(), extractReturnType(), extractScopedPath(), isPublic(), RustExtractor

### Community 91 - "Ruby Extractor Module"
Cohesion: 0.26
Nodes (4): extractAttrProperties(), extractParams(), getStringContent(), RubyExtractor

### Community 92 - "Cpp Module"
Cohesion: 0.16
Nodes (11): C++20 Concepts, C++ Language Prompt Snippet, Move Semantics, Smart Pointers, Go Language Prompt Snippet, Goroutines and Channels, Compiler-Enforced internal/ Encapsulation, Duck Typing (+3 more)

### Community 93 - "Prune Code Lessons Module"
Cohesion: 0.12
Nodes (12): args, __dirname, graph, graphPath, kept, legalPaths, lessons, lessonsPath (+4 more)

### Community 94 - "Readme Module 94"
Cohesion: 0.17
Nodes (13): Post-commit Auto-update Hook, Data Directory Convention (.ua vs .understand-anything), Diff Impact Analysis, Business Domain View, Incremental Re-analysis of Changed Files, Knowledge Graph JSON Artifact, MCP Server for Graph Queries, Multi-Agent Analysis Pipeline (+5 more)

### Community 95 - "Astro Module"
Cohesion: 0.14
Nodes (13): dependencies, astro@^6.1.6, engines, node, name, scripts, astro, build (+5 more)

### Community 96 - "Vite Staleness Module"
Cohesion: 0.15
Nodes (8): servers, startServer(), commitAll(), git(), graphDirectory(), HttpResult, servers, writeGraph()

### Community 97 - "Devdependencies Module"
Cohesion: 0.13
Nodes (15): tailwindcss, @types/d3-force, @types/react, @types/react-dom, devDependencies, tailwindcss@^4.0.0, @types/d3-force@^3.0.10, @types/react@^19.0.0 (+7 more)

### Community 98 - "Merge Subdomain Graphs Module"
Cohesion: 0.30
Nodes (6): _edge(), _graph(), _load_module(), _node(), TestCrossRunRecovery, TestStructuralEdgeDrops

### Community 99 - "Json Module 99"
Cohesion: 0.17
Nodes (14): devDependencies, @types/node@^25.5.0, typescript@^5.7.0, vitest@^3.1.0, @vitest/coverage-v8@3.2.4, @types/node, typescript, vitest (+6 more)

### Community 100 - "Hero Module"
Cohesion: 0.24
Nodes (13): Business Logic Spine, Code Structure Graph, Works With Claude Code, Codex, Cursor, Copilot, Gemini CLI, OpenCode, Diff Impact, Guided Tours, Knowledge Base Graph, Layer View, Stage 2: Map (+5 more)

### Community 101 - "2026 03 21 Module"
Cohesion: 0.15
Nodes (12): parsePluginConfig / PluginConfig discovery, PluginRegistry (core plugin registry), knowledge-graph-guide Agent, Multi-Platform Simple Implementation Plan, Pipeline Agents Moved To skills/understand/ Prompt Templates, GenericTreeSitterPlugin, LanguageConfig, LanguageConfigSchema (Zod v4) (+4 more)

### Community 102 - "Feature Request Module"
Cohesion: 0.14
Nodes (13): description, label, placeholder, body, attributes, id, type, validations (+5 more)

### Community 103 - "Question Module"
Cohesion: 0.14
Nodes (13): description, label, value, body, attributes, id, type, validations (+5 more)

### Community 104 - "Install Area"
Cohesion: 0.14
Nodes (7): __dirname, installPs1, installSh, ps1Rows, readme, repoRoot, shRows

### Community 105 - "Tsconfig Module"
Cohesion: 0.14
Nodes (13): compilerOptions, declaration, declarationMap, esModuleInterop, forceConsistentCasingInFileNames, lib, module, moduleResolution (+5 more)

### Community 106 - "Cpp Extractor Module"
Cohesion: 0.26
Nodes (6): CppExtractor, extractFuncDeclName(), extractParams(), extractReturnType(), isStatic(), unwrapDeclaratorName()

### Community 107 - "Go Extractor Module"
Cohesion: 0.27
Nodes (5): extractParams(), extractReceiverType(), extractResultType(), GoExtractor, isExported()

### Community 109 - "Language Module"
Cohesion: 0.22
Nodes (4): pythonConfig, typescriptConfig, LanguageRegistry, StrictLanguageConfigSchema

### Community 110 - "Swift Extractor Module"
Cohesion: 0.18
Nodes (9): builtinExtractors, extractor, parse(), require, withAnalysis(), withCalls(), require, TreeSitterLanguage (+1 more)

### Community 111 - "Python Module"
Cohesion: 0.17
Nodes (13): Async/Await with Task, Delegates and Events, C# Language Prompt Snippet, LINQ Queries, C# Records and Init-Only Setters, Promises and async/await, Asyncio Cooperative Concurrency, Context Managers (+5 more)

### Community 112 - "Github Area"
Cohesion: 0.17
Nodes (8): PR Version-Bump Checklist (five manifests), Repository Agent Guidance (CLAUDE.md), Agents Write Intermediate Results to Disk, Devin Claude-Plugin Compatibility Layer, Local Plugin Cache Test Workflow, Seven-Manifest Version Bump Rule, Plugin Monorepo Layout (core, dashboard, mcp, src, skills, agents), Viewer Package (npx tarball dashboard)

### Community 113 - "Overview Module"
Cohesion: 0.21
Nodes (12): Per-Node Complexity Badges (simple / moderate / complex), core/src/index.ts Barrel Hub Imported by Feature Modules, Understand Anything Dashboard Overview Screenshot, Directed Edge Labels (imports / exports) Between File Nodes, Start Guided Tour Call to Action, Knowledge Graph Canvas (React Flow node/edge view), Dashed Layer Group Containers Around Graph Nodes, Layers ON Legend with Per-Layer Node Counts (+4 more)

### Community 114 - "Merge Graphs Module"
Cohesion: 0.20
Nodes (4): _load_module(), MergeEdgeDirectionTests, _whole_file_node(), WholeFileImportIndexTests

### Community 116 - "Language Lesson Module"
Cohesion: 0.27
Nodes (10): BASE_CONCEPT_PATTERNS, buildConceptPatterns(), buildLanguageLessonPrompt(), detectLanguageConcepts(), extractJson(), getLanguageDisplayName(), LanguageLessonResult, parseLanguageLessonResponse() (+2 more)

### Community 117 - "Layer Detector Module"
Cohesion: 0.27
Nodes (8): applyLLMLayers(), buildLayerDetectionPrompt(), detectLayers(), LAYER_PATTERNS, LLMLayerResponse, matchFileToLayer(), parseLayerDetectionResponse(), toLayerId()

### Community 118 - "Python Extractor Module"
Cohesion: 0.29
Nodes (4): extractParams(), extractReturnType(), PythonExtractor, unwrapDecorated()

### Community 119 - "Readme Module"
Cohesion: 0.22
Nodes (9): Dark Luxury Dashboard Theme, Interactive Dashboard, Fuzzy and Semantic Search, Guided Learning Tours, Language Concept Callouts (12 patterns), --language Localized Output, Architectural Layer Visualization, Persona-Adaptive UI (+1 more)

### Community 120 - "Incremental Area"
Cohesion: 0.42
Nodes (7): Source-Evidence Audit After PR #683 Review Round 19, Shared Lexical Scope Tree (symbol-scopes.ts), Incremental Symbol-Loss Validation Contract, Declaration-Coverage Adapters, Symbol-Loss Publication Gate, Source Identity (path, kind, owner, name), Symbol-Loss Verification Matrix

### Community 124 - "Kotlin Module"
Cohesion: 0.27
Nodes (8): Coroutines and Flow, Kotlin Language Prompt Snippet, Extension Functions, Scope Functions, Scala Language Prompt Snippet, Effect Systems Cats Effect and ZIO, Higher-Kinded Types and Tagless-Final, Type Classes via Given Instances

### Community 125 - "Merge Recover Imports Module"
Cohesion: 0.22
Nodes (5): __dirname, fileNode(), MERGE_SCRIPT, PYTHON, wholeFileNode()

### Community 126 - "Github Area 126"
Cohesion: 0.28
Nodes (8): Bug Report Issue Template, Feature Request Issue Template, Pull Request Template, Code of Conduct, Contributor Covenant (spirit, not verbatim), Contributing Guide, Conventional Commit Prefixes, README Translation Guidelines

### Community 127 - "Readmes Area"
Cohesion: 0.25
Nodes (9): Understand Anything README, README (Español), README (日本語), README (한국어), README (Русский), README (Türkçe), README (Tiếng Việt), README (简体中文) (+1 more)

### Community 128 - "Vite Demo Module"
Cohesion: 0.22
Nodes (6): @tailwindcss/vite, vite, @vitejs/plugin-react, @tailwindcss/vite@^4.0.0, vite@^6.4.2, @vitejs/plugin-react@^4.3.0

### Community 129 - "Benchmark Area"
Cohesion: 0.31
Nodes (8): __dirname, expectInvalid(), expectValid(), regularStage(), schema, schemaPath, validateReport, validReport()

### Community 131 - "Compute Batches Module"
Cohesion: 0.22
Nodes (3): __dirname, FIXTURES, SCRIPT

### Community 132 - "2026 03 26 Module"
Cohesion: 0.36
Nodes (8): Project Homepage Design, "The Reveal" Cinematic Scroll-Driven Homepage, Homepage Visual Design System (dark gold palette), Theme System Design, Accent Swatch Customization (curated, no free picker), Hardcoded Color Consolidation into CSS Variables, applyTheme / deriveFromAccent Theme Engine, Curated Theme Preset System (5 presets)

### Community 134 - "Scan Project Module"
Cohesion: 0.29
Nodes (5): __dirname, _runScriptOutputDirs, SCRIPT, setupNFiles(), setupTree()

### Community 135 - "Viewer Module"
Cohesion: 0.32
Nodes (6): fixtureGraph(), git(), REPO_ROOT, setupProject(), VIEWER_BIN, VIEWER_DIST

### Community 136 - "Tree Sitter Dart Area"
Cohesion: 0.25
Nodes (7): description, files, license, main, name, type, version

### Community 137 - "Tree Sitter Swift Area"
Cohesion: 0.25
Nodes (7): description, files, license, main, name, type, version

### Community 138 - "Dockerfile Module"
Cohesion: 0.29
Nodes (6): Dockerfile Language Prompt Snippet, ENTRYPOINT versus CMD, Multi-Stage Builds, Shell Language Prompt Snippet, Shell Functions, Pipes and Redirection

### Community 139 - "Graphql Module"
Cohesion: 0.29
Nodes (7): GraphQL Language Prompt Snippet, Schema Stitching and Federation, GraphQL Resolvers, GraphQL Type System, Protobuf Language Prompt Snippet, Oneof Mutually Exclusive Field Groups, Protobuf Service RPC Definitions

### Community 140 - "Javascript Module"
Cohesion: 0.29
Nodes (8): Closures, JavaScript Language Prompt Snippet, Event Loop Concurrency Model, ES Modules versus CommonJS, JSON Language Prompt Snippet, JSON Schema Validation, JSON Strict Syntax, JSONC JSON5 and JSON Lines Variants

### Community 141 - "Benchmarks Area"
Cohesion: 0.43
Nodes (7): Large Monorepo Benchmark Guide, Deterministic Benchmark Harness, JSON+Markdown Report Pair Contract, Benchmark Reproducibility Protocol, TensorFlow v2.19.0 Reproduction Recipe, Sample Large Repository Benchmark Report (459 files), Tree-sitter + LLM Hybrid Analysis

### Community 142 - "2026 03 14 Module"
Cohesion: 0.29
Nodes (6): Advanced Skill Commands (/understand-diff, /understand-explain, /understand-onboard), buildDiffContext / formatDiffAnalysis (diff-analyzer.ts), buildExplainContext / formatExplainPrompt (explain-builder.ts), buildOnboardingGuide (onboard-builder.ts), Phase 4 (Advanced) Implementation Plan, /understand-diff Skill

### Community 143 - "Overview Domain Module"
Cohesion: 0.38
Nodes (6): Domain View Mode, Frontend Entry Point, microservices-demo Knowledge Graph, Persona Navigation (Overview / Learn / Deep Dive), Tour Panel (Step 3 of 15), Understand Anything Dashboard (Overview)

### Community 147 - "Miscellaneous Module"
Cohesion: 0.29
Nodes (7): scripts, build, build:demo, dev, preview, test, test:watch

### Community 148 - "Fileexplorer Module"
Cohesion: 0.48
Nodes (6): bestFileNode(), buildFileTree(), FileEntry, FileExplorer(), FileTreeRow(), normalizeFilePath()

### Community 149 - "Yml Module"
Cohesion: 0.33
Nodes (5): blank_issues_enabled, contact_links, about, name, url

### Community 150 - "Symbol Scopes Module"
Cohesion: 0.33
Nodes (4): inspect(), local, require, unknown

### Community 151 - "Hero Module 151"
Cohesion: 0.50
Nodes (4): Understand Anything Hero Banner, Codebase to Knowledge Graph Transformation, Layered Node-Link Knowledge Graph (After), Tangled File Dependency Web (Before)

### Community 152 - "Tsconfig Module 152"
Cohesion: 0.40
Nodes (4): exclude, extends, include, astro/tsconfigs/strict

### Community 153 - "Layout Worker Module"
Cohesion: 0.40
Nodes (4): @dagrejs/dagre, @dagrejs/dagre@^2.0.4, LayoutMessage, LayoutResult

### Community 157 - "Ruby Module"
Cohesion: 0.50
Nodes (5): PHP Traits for Horizontal Code Reuse, Blocks Procs and Lambdas, Ruby Language Prompt Snippet, Ruby Metaprogramming, Mixins via include and extend

### Community 158 - "2026 03 14 Module 158"
Cohesion: 0.50
Nodes (4): cosineSimilarity, SemanticSearchEngine (embedding search), Homepage Section Components (Nav, Hero, Showcase, Features, Install, Footer), IntersectionObserver Scroll-Reveal Animation

### Community 159 - "2026 03 15 Module"
Cohesion: 0.67
Nodes (3): Astro Scroll-Driven Homepage, GitHub Actions Homepage Deployment, Homepage Implementation Plan

### Community 161 - "Egonexai Area"
Cohesion: 0.83
Nodes (3): Egonex Logo (puzzle-piece mascot on violet circle), Circular Badge Logo Lockup, Puzzle-Piece Mascot with Face

### Community 162 - "Tree Sitter Typescript Module"
Cohesion: 0.33
Nodes (4): tree-sitter-typescript, tree-sitter-typescript@^0.23.2, zod@^4.3.6, zod

### Community 164 - "Markdown Module"
Cohesion: 0.50
Nodes (4): Architecture Decision Records as Markdown, Markdown Language Prompt Snippet, Fenced Code Blocks, YAML Front Matter

### Community 166 - "Miscellaneous Module 166"
Cohesion: 0.67
Nodes (3): scripts, build, test

## Ambiguous Edges - Review These
- `Seven-Manifest Version Bump Rule` → `PR Version-Bump Checklist (five manifests)`  [AMBIGUOUS]
  .github/PULL_REQUEST_TEMPLATE.md · relation: conceptually_related_to
- `SemanticSearchEngine (embedding search)` → `Homepage Section Components (Nav, Hero, Showcase, Features, Install, Footer)`  [AMBIGUOUS]
  docs/superpowers/plans/2026-03-14-phase4-implementation.md · relation: conceptually_related_to
- `Remove Language and Framework Addendums From Phase 2 Batches` → `Type-Aware Agent Prompt Updates`  [AMBIGUOUS]
  docs/superpowers/plans/2026-03-28-understand-anything-extension-impl.md · relation: conceptually_related_to
- `Knowledge Graph JSON Structure Reference` → `Django Framework Addendum`  [AMBIGUOUS]
  understand-anything-plugin/skills/understand/frameworks/django.md · relation: conceptually_related_to
- `Per-Node Complexity Badges (simple / moderate / complex)` → `core/src/index.ts Barrel Hub Imported by Feature Modules`  [AMBIGUOUS]
  assets/overview.png · relation: conceptually_related_to
- `Graph Stats Panel (94 nodes, 175 edges, 7 layers, 3 types)` → `staleness.ts (SHA-based staleness detection via getChangedFiles and isStale)`  [AMBIGUOUS]
  homepage/public/images/overview.png · relation: conceptually_related_to

## Knowledge Gaps
- **122 isolated node(s):** `astro/tsconfigs/strict`, `/understand-dashboard Command`, `Fuzzy and Semantic Search`, `Diff Impact Analysis`, `Persona-Adaptive UI` (+117 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1189 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **33 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `StructuralAnalysis` connect `Swift Extractor Module` to `Registry Module`, `Fingerprint Module`, `Protobuf Parser Module`, `Symbol Scopes Module`, `Dart Extractor Module`, `Types Module`, `Scala Extractor Module`, `Typescript Extractor Module`, `Graph Builder Module`, `Csharp Extractor Module`, `Java Extractor Module`, `Kotlin Extractor Module`, `Rust Extractor Module`, `Ruby Extractor Module`, `Cpp Extractor Module`, `Go Extractor Module`, `Tree Sitter Plugin Module`, `Swift Extractor Module`, `Python Extractor Module`?**
  _High betweenness centrality (0.039) - this node is a cross-community bridge._
- **What connects `astro/tsconfigs/strict`, `/understand-dashboard Command`, `Fuzzy and Semantic Search` to the rest of the system?**
  _122 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Large Repo Benchmark Module` be split into smaller, more focused modules?**
  _Cohesion score 0.0454172366621067 - nodes in this community are weakly interconnected._
- **Why does `LanguageConfig` connect `Batch Module` to `Kubernetes Module`, `Fingerprint Module`, `Language Registry Module`, `Swift Extractor Module`, `Tree Sitter Plugin Module`, `Framework Registry Module`, `Language Lesson Module`, `Json Schema Module`?**
  _High betweenness centrality (0.012) - this node is a cross-community bridge._
- **Should `Finalize Incremental Module` be split into smaller, more focused modules?**
  _Cohesion score 0.050140056022408966 - nodes in this community are weakly interconnected._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `Seven-Manifest Version Bump Rule` and `PR Version-Bump Checklist (five manifests)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `SemanticSearchEngine (embedding search)` and `Homepage Section Components (Nav, Hero, Showcase, Features, Install, Footer)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
Last updated: 2026-12-25

# مكتبة pytest_impacted للغة APL

مكتبة pytest_impacted للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pytest_impacted`.

## التثبيت

```
عمار مكتبة تحميل pytest_impacted
```

أو من داخل مشروعك:

```apl
استورد pytest_impacted
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pytest_impacted`، فلازم تكون متسطبة:

```
pip install pytest-impacted
```

## الكلمات اللي بتضيفها

**229 عنصراً عربياً** (الدوال: 181، الثوابت: 48).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مكتبة_ابي_بويلد_ستراتيجي_ويث_يكستينسيونس` | `pytest_impacted.api.build_strategy_with_extensions` | دالة |
| `مكتبة_ابي_جلب_يمباكتيد_تيستس` | `pytest_impacted.api.get_impacted_tests` | دالة |
| `مكتبة_ابي_مطابقات_يمباكتيد_تيستس` | `pytest_impacted.api.matches_impacted_tests` | دالة |
| `مكتبة_ابي_يمباكتيد_تيست_ماتشير` | `pytest_impacted.api.impacted_test_matcher` | دالة |
| `مكتبة_بارسينج_اقرأ_ساورك` | `pytest_impacted.parsing.read_source` | دالة |
| `مكتبة_بارسينج_بارس_بيتيست_بلوجينس` | `pytest_impacted.parsing.parse_pytest_plugins` | دالة |
| `مكتبة_بارسينج_بارس_ستار_يمبورتس` | `pytest_impacted.parsing.parse_star_imports` | دالة |
| `مكتبة_بارسينج_بارس_كل_ناميس` | `pytest_impacted.parsing.parse_all_names` | دالة |
| `مكتبة_بارسينج_بارس_ملف_يمبورتس` | `pytest_impacted.parsing.parse_file_imports` | دالة |
| `مكتبة_بارسينج_بيتيست_بلوجينس_ين` | `pytest_impacted.parsing.pytest_plugins_in` | دالة |
| `مكتبة_بارسينج_ستار_يمبورتس_ين` | `pytest_impacted.parsing.star_imports_in` | دالة |
| `مكتبة_بارسينج_قسّم_ملف_يمبورتس` | `pytest_impacted.parsing.split_file_imports` | دالة |
| `مكتبة_بارسينج_نورماليز_مسار` | `pytest_impacted.parsing.normalize_path` | دالة |
| `مكتبة_بارسينج_هل_باكاج_ملف` | `pytest_impacted.parsing.is_package_file` | دالة |
| `مكتبة_بارسينج_هل_تيست_مودول` | `pytest_impacted.parsing.is_test_module` | دالة |
| `مكتبة_بارسينج_هل_كونفتيست_مودول` | `pytest_impacted.parsing.is_conftest_module` | دالة |
| `مكتبة_باكيندس_باكيند` | `pytest_impacted.backends.Backend` | دالة |
| `مكتبة_باكيندس_باكيند_فور` | `pytest_impacted.backends.backend_for` | دالة |
| `مكتبة_باكيندس_باكيند_يمبورتس` | `pytest_impacted.backends.Backend.imports` | دالة |
| `مكتبة_باكيندس_باكيند_يمبورتس_حسب_اسم` | `pytest_impacted.backends.Backend.imports_by_name` | دالة |
| `مكتبة_باكيندس_بيثون_باكيند` | `pytest_impacted.backends.PythonBackend` | دالة |
| `مكتبة_باكيندس_بيثون_باكيند_يمبورتس` | `pytest_impacted.backends.PythonBackend.imports` | دالة |
| `مكتبة_باكيندس_بيثون_باكيند_يمبورتس_حسب_اسم` | `pytest_impacted.backends.PythonBackend.imports_by_name` | دالة |
| `مكتبة_باكيندس_روست_باكيند` | `pytest_impacted.backends.RustBackend` | دالة |
| `مكتبة_باكيندس_روست_باكيند_يمبورتس` | `pytest_impacted.backends.RustBackend.imports` | دالة |
| `مكتبة_باكيندس_روست_باكيند_يمبورتس_حسب_اسم` | `pytest_impacted.backends.RustBackend.imports_by_name` | دالة |
| `مكتبة_باكيندس_ساورك` | `pytest_impacted.backends.Source` | دالة |
| `مكتبة_باكيندس_ويث_فالباك` | `pytest_impacted.backends.WithFallback` | دالة |
| `مكتبة_باكيندس_ويث_فالباك_يمبورتس` | `pytest_impacted.backends.WithFallback.imports` | دالة |
| `مكتبة_باكيندس_ويث_فالباك_يمبورتس_حسب_اسم` | `pytest_impacted.backends.WithFallback.imports_by_name` | دالة |
| `مكتبة_بلوجين_بيتيست_ادوبتيون` | `pytest_impacted.plugin.pytest_addoption` | دالة |
| `مكتبة_بلوجين_بيتيست_تيرمينال_سوماري` | `pytest_impacted.plugin.pytest_terminal_summary` | دالة |
| `مكتبة_بلوجين_بيتيست_تيستنوديدون` | `pytest_impacted.plugin.pytest_testnodedown` | دالة |
| `مكتبة_بلوجين_بيتيست_ديسيليكت_ونيمباكتيد` | `pytest_impacted.plugin.pytest_deselect_unimpacted` | دالة |
| `مكتبة_بلوجين_بيتيست_ريبورت_هيدير` | `pytest_impacted.plugin.pytest_report_header` | دالة |
| `مكتبة_بلوجين_بيتيست_سيسيونستارت` | `pytest_impacted.plugin.pytest_sessionstart` | دالة |
| `مكتبة_بلوجين_بيتيست_سيسيونفينيش` | `pytest_impacted.plugin.pytest_sessionfinish` | دالة |
| `مكتبة_بلوجين_بيتيست_كوليكتيون_موديفيتيمس` | `pytest_impacted.plugin.pytest_collection_modifyitems` | دالة |
| `مكتبة_بلوجين_بيتيست_كونفيجور` | `pytest_impacted.plugin.pytest_configure` | دالة |
| `مكتبة_بلوجين_بيتيست_كونفيجور_نود` | `pytest_impacted.plugin.pytest_configure_node` | دالة |
| `مكتبة_بلوجين_جلب_خيار_فروم_إعداد` | `pytest_impacted.plugin.get_option_from_config` | دالة |
| `مكتبة_بلوجين_فاليدات_أساس_برانتش` | `pytest_impacted.plugin.validate_base_branch` | دالة |
| `مكتبة_بلوجين_فاليدات_إعداد` | `pytest_impacted.plugin.validate_config` | دالة |
| `مكتبة_بلوجين_فاليدات_تيستس_دير` | `pytest_impacted.plugin.validate_tests_dir` | دالة |
| `مكتبة_بلوجين_فاليدات_ريبوسيتوري` | `pytest_impacted.plugin.validate_repository` | دالة |
| `مكتبة_بلوجين_فاليدات_مودول` | `pytest_impacted.plugin.validate_module` | دالة |
| `مكتبة_ترافيرسال_امسح_ديسكوفيري_ذاكرة_مؤقتة` | `pytest_impacted.traversal.clear_discovery_cache` | دالة |
| `مكتبة_ترافيرسال_باكاج_اسم_إلى_مسار` | `pytest_impacted.traversal.package_name_to_path` | دالة |
| `مكتبة_ترافيرسال_بروجيكت_مودوليس` | `pytest_impacted.traversal.ProjectModules` | دالة |
| `مكتبة_ترافيرسال_بيثونباث_روتس` | `pytest_impacted.traversal.pythonpath_roots` | دالة |
| `مكتبة_ترافيرسال_تكرار_ناميسباك` | `pytest_impacted.traversal.iter_namespace` | دالة |
| `مكتبة_ترافيرسال_جد_نون_باكاج_بريفيكس` | `pytest_impacted.traversal.find_non_package_prefix` | دالة |
| `مكتبة_ترافيرسال_ديسكوفير_ابليكاتيون_فيليس` | `pytest_impacted.traversal.discover_application_files` | دالة |
| `مكتبة_ترافيرسال_ديسكوفير_انسيستور_كونفتيستس` | `pytest_impacted.traversal.discover_ancestor_conftests` | دالة |
| `مكتبة_ترافيرسال_ديسكوفير_بروجيكت_مودوليس` | `pytest_impacted.traversal.discover_project_modules` | دالة |
| `مكتبة_ترافيرسال_ديسكوفير_سوبمودوليس` | `pytest_impacted.traversal.discover_submodules` | دالة |
| `مكتبة_ترافيرسال_روتليس_تيست_ديرس` | `pytest_impacted.traversal.rootless_test_dirs` | دالة |
| `مكتبة_ترافيرسال_ريسولف_فيليس_إلى_مودوليس` | `pytest_impacted.traversal.resolve_files_to_modules` | دالة |
| `مكتبة_ترافيرسال_ريسولف_مودوليس_إلى_فيليس` | `pytest_impacted.traversal.resolve_modules_to_files` | دالة |
| `مكتبة_ترافيرسال_ريل_مسار` | `pytest_impacted.traversal.real_path` | دالة |
| `مكتبة_ترافيرسال_فورجيت_ليستينجس` | `pytest_impacted.traversal.forget_listings` | دالة |
| `مكتبة_ترافيرسال_قسّم_يمبورت_روتس` | `pytest_impacted.traversal.split_import_roots` | دالة |
| `مكتبة_ترافيرسال_كانونيكال_روت` | `pytest_impacted.traversal.canonical_root` | دالة |
| `مكتبة_ترافيرسال_لوكات_مودول` | `pytest_impacted.traversal.locate_module` | دالة |
| `مكتبة_ترافيرسال_مسار_إلى_باكاج_اسم` | `pytest_impacted.traversal.path_to_package_name` | دالة |
| `مكتبة_ترافيرسال_مودول_أجزاء` | `pytest_impacted.traversal.module_parts` | دالة |
| `مكتبة_ترافيرسال_مودوليس_فور_فيليس` | `pytest_impacted.traversal.modules_for_files` | دالة |
| `مكتبة_ترافيرسال_والكيد_ديريكتوري` | `pytest_impacted.traversal.walked_directory` | دالة |
| `مكتبة_ترافيرسال_وناميبل_تيستس_دير` | `pytest_impacted.traversal.unnameable_tests_dir` | دالة |
| `مكتبة_ترافيرسال_يمبورت_أساس` | `pytest_impacted.traversal.import_base` | دالة |
| `مكتبة_ترافيرسال_يمبورت_روتس` | `pytest_impacted.traversal.import_roots` | دالة |
| `مكتبة_جراف_باكاج_ميمبيرس` | `pytest_impacted.graph.package_members` | دالة |
| `مكتبة_جراف_بويلد_ديب_تري` | `pytest_impacted.graph.build_dep_tree` | دالة |
| `مكتبة_جراف_ريتشيد_فروم` | `pytest_impacted.graph.reached_from` | دالة |
| `مكتبة_جراف_ريسولف_فيليس_إلى_نوديس` | `pytest_impacted.graph.resolve_files_to_nodes` | دالة |
| `مكتبة_جراف_ريسولف_يمباكتيد_تيستس` | `pytest_impacted.graph.resolve_impacted_tests` | دالة |
| `مكتبة_جراف_لينك_تشانجيد_فيليس` | `pytest_impacted.graph.link_changed_files` | دالة |
| `مكتبة_جراف_مفاتيح_اسوميد_روت` | `pytest_impacted.graph_keys.AssumedRoot` | دالة |
| `مكتبة_جراف_مفاتيح_جراف` | `pytest_impacted.graph_keys.Graph` | دالة |
| `مكتبة_جراف_مفاتيح_فقط_ريتشيس` | `pytest_impacted.graph_keys.only_reaches` | دالة |
| `مكتبة_جراف_مفاتيح_مي_هولد_ريتش_فقط_يدجيس` | `pytest_impacted.graph_keys.may_hold_reach_only_edges` | دالة |
| `مكتبة_جراف_مفاتيح_نود` | `pytest_impacted.graph_keys.Node` | دالة |
| `مكتبة_جراف_مفاتيح_يدج` | `pytest_impacted.graph_keys.Edge` | دالة |
| `مكتبة_جراف_نوديس_ناميد` | `pytest_impacted.graph.nodes_named` | دالة |
| `مكتبة_جراف_نوديس_ناميد_يتش` | `pytest_impacted.graph.nodes_named_each` | دالة |
| `مكتبة_جراف_نوديس_وندير` | `pytest_impacted.graph.nodes_under` | دالة |
| `مكتبة_جراف_هل_تيست_نود` | `pytest_impacted.graph.is_test_node` | دالة |
| `مكتبة_جلوبس_بارس_ينفاليداتيون_باتيرنس` | `pytest_impacted.globs.parse_invalidation_patterns` | دالة |
| `مكتبة_جلوبس_جلوب_ريفوسال` | `pytest_impacted.globs.glob_refusal` | دالة |
| `مكتبة_جلوبس_مطابقات_أي_جلوب` | `pytest_impacted.globs.matches_any_glob` | دالة |
| `مكتبة_جلوبس_مطابقات_ديبيندينسي_ملف` | `pytest_impacted.globs.matches_dependency_file` | دالة |
| `مكتبة_جلوبس_نورماليس_جلوب` | `pytest_impacted.globs.normalise_glob` | دالة |
| `مكتبة_جلوبس_يملك_ديبيندينسي_ملف_تشانجيس` | `pytest_impacted.globs.has_dependency_file_changes` | دالة |
| `مكتبة_جيت_تشانج` | `pytest_impacted.git.Change` | دالة |
| `مكتبة_جيت_تشانج_ضبط` | `pytest_impacted.git.ChangeSet` | دالة |
| `مكتبة_جيت_تشانج_ضبط_فروم_جيت_ديف_اسم_ستاتوس_اوتبوت` | `pytest_impacted.git.ChangeSet.from_git_diff_name_status_output` | دالة |
| `مكتبة_جيت_تشيك_ريبوسيتوري` | `pytest_impacted.git.check_repository` | دالة |
| `مكتبة_جيت_جد_ريبو` | `pytest_impacted.git.find_repo` | دالة |
| `مكتبة_جيت_جد_يمباكتيد_فيليس_ين_ريبو` | `pytest_impacted.git.find_impacted_files_in_repo` | دالة |
| `مكتبة_جيت_جيت_خطأ` | `pytest_impacted.git.GitError` | دالة |
| `مكتبة_جيت_جيت_ستاتوس` | `pytest_impacted.git.GitStatus` | دالة |
| `مكتبة_جيت_جيت_ستاتوس_فروم_جيت_ديف_اسم_ستاتوس` | `pytest_impacted.git.GitStatus.from_git_diff_name_status` | دالة |
| `مكتبة_جيت_جيت_ونافيلابل_خطأ` | `pytest_impacted.git.GitUnavailableError` | دالة |
| `مكتبة_جيت_ريف_ارجس` | `pytest_impacted.git.rev_args` | دالة |
| `مكتبة_جيت_فاليدات_ريف` | `pytest_impacted.git.validate_rev` | دالة |
| `مكتبة_جيت_فيليس_جيت_كنوس` | `pytest_impacted.git.files_git_knows` | دالة |
| `مكتبة_جيت_نورماليز_جيت_باثس` | `pytest_impacted.git.normalize_git_paths` | دالة |
| `مكتبة_جيت_يمباكتيد_فيليس_فور_برانتش_نمط` | `pytest_impacted.git.impacted_files_for_branch_mode` | دالة |
| `مكتبة_جيت_يمباكتيد_فيليس_فور_ونستاجيد_نمط` | `pytest_impacted.git.impacted_files_for_unstaged_mode` | دالة |
| `مكتبة_جيت_ينفاليد_جيت_ريف_خطأ` | `pytest_impacted.git.InvalidGitRefError` | دالة |
| `مكتبة_خيارات_خيار` | `pytest_impacted.options.Option` | دالة |
| `مكتبة_خيارات_كلي` | `pytest_impacted.options.Cli` | دالة |
| `مكتبة_خيارات_كيند` | `pytest_impacted.options.Kind` | دالة |
| `مكتبة_خيارات_ونيمباكتيد` | `pytest_impacted.options.Unimpacted` | دالة |
| `مكتبة_ديسبلي_ديسكريب` | `pytest_impacted.display.describe` | دالة |
| `مكتبة_ديسبلي_نوتيفي` | `pytest_impacted.display.notify` | دالة |
| `مكتبة_ديسبلي_وارن` | `pytest_impacted.display.warn` | دالة |
| `مكتبة_ديناميك_يمبورتس_ارجومينت` | `pytest_impacted.dynamic_imports.Argument` | دالة |
| `مكتبة_ديناميك_يمبورتس_بارس_ديناميك_يمبورتس` | `pytest_impacted.dynamic_imports.parse_dynamic_imports` | دالة |
| `مكتبة_ديناميك_يمبورتس_ديناميك_يمبورتس` | `pytest_impacted.dynamic_imports.DynamicImports` | دالة |
| `مكتبة_ديناميك_يمبورتس_لودير` | `pytest_impacted.dynamic_imports.Loader` | دالة |
| `مكتبة_ديناميك_يمبورتس_ناميس` | `pytest_impacted.dynamic_imports.Names` | دالة |
| `مكتبة_ستراتيجيس_AST_يمباكت_ستراتيجي` | `pytest_impacted.strategies.ASTImpactStrategy` | دالة |
| `مكتبة_ستراتيجيس_AST_يمباكت_ستراتيجي_جد_يمباكتيد_تيستس` | `pytest_impacted.strategies.ASTImpactStrategy.find_impacted_tests` | دالة |
| `مكتبة_ستراتيجيس_امسح_ديب_تري_ذاكرة_مؤقتة` | `pytest_impacted.strategies.clear_dep_tree_cache` | دالة |
| `مكتبة_ستراتيجيس_بيتيست_يمباكت_ستراتيجي` | `pytest_impacted.strategies.PytestImpactStrategy` | دالة |
| `مكتبة_ستراتيجيس_بيتيست_يمباكت_ستراتيجي_جد_يمباكتيد_تيستس` | `pytest_impacted.strategies.PytestImpactStrategy.find_impacted_tests` | دالة |
| `مكتبة_ستراتيجيس_جد_تيست_مودوليس_وندير` | `pytest_impacted.strategies.find_test_modules_under` | دالة |
| `مكتبة_ستراتيجيس_جلب_افتراضي_ستراتيجيس` | `pytest_impacted.strategies.get_default_strategies` | دالة |
| `مكتبة_ستراتيجيس_ديبيندينسي_ملف_يمباكت_ستراتيجي` | `pytest_impacted.strategies.DependencyFileImpactStrategy` | دالة |
| `مكتبة_ستراتيجيس_ديبيندينسي_ملف_يمباكت_ستراتيجي_جد_يمباكتيد_تيستس` | `pytest_impacted.strategies.DependencyFileImpactStrategy.find_impacted_tests` | دالة |
| `مكتبة_ستراتيجيس_شغّل_انسخ` | `pytest_impacted.strategies.run_copy` | دالة |
| `مكتبة_ستراتيجيس_كومبوسيت_يمباكت_ستراتيجي` | `pytest_impacted.strategies.CompositeImpactStrategy` | دالة |
| `مكتبة_ستراتيجيس_كومبوسيت_يمباكت_ستراتيجي_تيردون` | `pytest_impacted.strategies.CompositeImpactStrategy.teardown` | دالة |
| `مكتبة_ستراتيجيس_كومبوسيت_يمباكت_ستراتيجي_جد_يمباكتيد_تيستس` | `pytest_impacted.strategies.CompositeImpactStrategy.find_impacted_tests` | دالة |
| `مكتبة_ستراتيجيس_كومبوسيت_يمباكت_ستراتيجي_سيتوب` | `pytest_impacted.strategies.CompositeImpactStrategy.setup` | دالة |
| `مكتبة_ستراتيجيس_كومبوسيت_يمباكت_ستراتيجي_ينريتش_ديب_تري` | `pytest_impacted.strategies.CompositeImpactStrategy.enrich_dep_tree` | دالة |
| `مكتبة_ستراتيجيس_كونفتيست_يمبورت_يمباكت_ستراتيجي` | `pytest_impacted.strategies.ConftestImportImpactStrategy` | دالة |
| `مكتبة_ستراتيجيس_كونفتيست_يمبورت_يمباكت_ستراتيجي_جد_يمباكتيد_تيستس` | `pytest_impacted.strategies.ConftestImportImpactStrategy.find_impacted_tests` | دالة |
| `مكتبة_ستراتيجيس_مخزّن_بويلد_ديب_تري` | `pytest_impacted.strategies.cached_build_dep_tree` | دالة |
| `مكتبة_ستراتيجيس_يمباكت_ستراتيجي` | `pytest_impacted.strategies.ImpactStrategy` | دالة |
| `مكتبة_ستراتيجيس_يمباكت_ستراتيجي_تيردون` | `pytest_impacted.strategies.ImpactStrategy.teardown` | دالة |
| `مكتبة_ستراتيجيس_يمباكت_ستراتيجي_جد_يمباكتيد_تيستس` | `pytest_impacted.strategies.ImpactStrategy.find_impacted_tests` | دالة |
| `مكتبة_ستراتيجيس_يمباكت_ستراتيجي_سيتوب` | `pytest_impacted.strategies.ImpactStrategy.setup` | دالة |
| `مكتبة_ستراتيجيس_يمباكت_ستراتيجي_ينريتش_ديب_تري` | `pytest_impacted.strategies.ImpactStrategy.enrich_dep_tree` | دالة |
| `مكتبة_ستراتيجيس_ينفاليداتيون_ملف_يمباكت_ستراتيجي` | `pytest_impacted.strategies.InvalidationFileImpactStrategy` | دالة |
| `مكتبة_ستراتيجيس_ينفاليداتيون_ملف_يمباكت_ستراتيجي_جد_يمباكتيد_تيستس` | `pytest_impacted.strategies.InvalidationFileImpactStrategy.find_impacted_tests` | دالة |
| `مكتبة_فاليداتيون_تيستس_دير_بروبليم` | `pytest_impacted.validation.tests_dir_problem` | دالة |
| `مكتبة_فاليداتيون_مودول_بروبليم` | `pytest_impacted.validation.module_problem` | دالة |
| `مكتبة_فاليداتيون_نورماليزيد_مودول` | `pytest_impacted.validation.normalized_module` | دالة |
| `مكتبة_كلي_كونفيجور_تسجيل` | `pytest_impacted.cli.configure_logging` | دالة |
| `مكتبة_ملف_طبّق_بارس_ملف_طبّق` | `pytest_impacted.file_map.parse_file_map` | دالة |
| `مكتبة_ملف_طبّق_طبّق_تشانجيد_فيليس` | `pytest_impacted.file_map.map_changed_files` | دالة |
| `مكتبة_ملف_طبّق_فيليس_عند` | `pytest_impacted.file_map.files_at` | دالة |
| `مكتبة_ملف_طبّق_ونكنون_باثس` | `pytest_impacted.file_map.unknown_paths` | دالة |
| `مكتبة_موديس_جيت_نمط` | `pytest_impacted.modes.GitMode` | دالة |
| `مكتبة_موديس_ينفاليداتيون_سكوب` | `pytest_impacted.modes.InvalidationScope` | دالة |
| `مكتبة_نوع_فقط_مودول_ليفيل` | `pytest_impacted.type_only.module_level` | دالة |
| `مكتبة_نوع_فقط_مينتيونس` | `pytest_impacted.type_only.mentions` | دالة |
| `مكتبة_نوع_فقط_نوع_فقط_يمبورتس` | `pytest_impacted.type_only.type_only_imports` | دالة |
| `مكتبة_نوع_فقط_هل_نوع_تشيكينج` | `pytest_impacted.type_only.is_type_checking` | دالة |
| `مكتبة_يكستينسيونس_إعداد_خيار` | `pytest_impacted.extensions.ConfigOption` | دالة |
| `مكتبة_يكستينسيونس_امسح_يكستينسيون_ذاكرة_مؤقتة` | `pytest_impacted.extensions.clear_extension_cache` | دالة |
| `مكتبة_يكستينسيونس_تشيك_يكست_إعداد` | `pytest_impacted.extensions.check_ext_config` | دالة |
| `مكتبة_يكستينسيونس_جلب_يكست_كلي_علم` | `pytest_impacted.extensions.get_ext_cli_flag` | دالة |
| `مكتبة_يكستينسيونس_جلب_يكست_يني_اسم` | `pytest_impacted.extensions.get_ext_ini_name` | دالة |
| `مكتبة_يكستينسيونس_حمّل_يكستينسيونس` | `pytest_impacted.extensions.load_extensions` | دالة |
| `مكتبة_يكستينسيونس_ستراتيجي_بروتوكول` | `pytest_impacted.extensions.StrategyProtocol` | دالة |
| `مكتبة_يكستينسيونس_ستراتيجي_بروتوكول_جد_يمباكتيد_تيستس` | `pytest_impacted.extensions.StrategyProtocol.find_impacted_tests` | دالة |
| `مكتبة_يكستينسيونس_فاليدات_ستراتيجي_كلاس` | `pytest_impacted.extensions.validate_strategy_class` | دالة |
| `مكتبة_يكستينسيونس_كويرك_قيمة` | `pytest_impacted.extensions.coerce_value` | دالة |
| `مكتبة_يكستينسيونس_يكستينسيون_ميتاداتا` | `pytest_impacted.extensions.ExtensionMetadata` | دالة |
| `مكتبة_يكستينسيونس_ينابليد_يكستينسيون_ميتاداتا` | `pytest_impacted.extensions.enabled_extension_metadata` | دالة |
| `مكتبة_يكستينسيونس_ينستانتيات_ستراتيجي` | `pytest_impacted.extensions.instantiate_strategy` | دالة |
| `مكتبة_يني_بيتيست_إعداد` | `pytest_impacted.ini.PytestConfig` | دالة |
| `مكتبة_يني_بيتيست_إعداد_ارجس` | `pytest_impacted.ini.PytestConfig.args` | دالة |
| `مكتبة_يني_بيتيست_إعداد_باثس` | `pytest_impacted.ini.PytestConfig.paths` | دالة |
| `مكتبة_يني_بيتيست_إعداد_علم` | `pytest_impacted.ini.PytestConfig.flag` | دالة |
| `مكتبة_يني_بيتيست_إعداد_نص` | `pytest_impacted.ini.PytestConfig.string` | دالة |
| `مكتبة_يني_جد_بيتيست_إعداد` | `pytest_impacted.ini.find_pytest_config` | دالة |
| `مكتبة_يني_حمّل_بيتيست_إعداد` | `pytest_impacted.ini.load_pytest_config` | دالة |
| `مكتبة_بلوجين_NOT_يمباكتيد` | `pytest_impacted.plugin.NOT_IMPACTED` | ثابت |
| `مكتبة_بلوجين_دائماً_RUN` | `pytest_impacted.plugin.ALWAYS_RUN` | ثابت |
| `مكتبة_ترافيرسال_LAST_ريسورت_بريفيكس` | `pytest_impacted.traversal.LAST_RESORT_PREFIX` | ثابت |
| `مكتبة_جراف_LAST_ريسورت_بريفيكس` | `pytest_impacted.graph.LAST_RESORT_PREFIX` | ثابت |
| `مكتبة_جراف_مفاتيح_اسوميد_روت_اكتيف` | `pytest_impacted.graph_keys.AssumedRoot.ACTIVE` | ثابت |
| `مكتبة_جراف_مفاتيح_اسوميد_روت_جاتيويس` | `pytest_impacted.graph_keys.AssumedRoot.GATEWAYS` | ثابت |
| `مكتبة_جراف_مفاتيح_اسوميد_روت_سيرتين` | `pytest_impacted.graph_keys.AssumedRoot.CERTAIN` | ثابت |
| `مكتبة_جراف_مفاتيح_جراف_RUNS_INIT` | `pytest_impacted.graph_keys.Graph.RUNS_INIT` | ثابت |
| `مكتبة_جراف_مفاتيح_جراف_اسوميد_ROOTS` | `pytest_impacted.graph_keys.Graph.ASSUMED_ROOTS` | ثابت |
| `مكتبة_جراف_مفاتيح_جراف_الياسيس` | `pytest_impacted.graph_keys.Graph.ALIASES` | ثابت |
| `مكتبة_جراف_مفاتيح_جراف_باسيدير_EDGES` | `pytest_impacted.graph_keys.Graph.BASEDIR_EDGES` | ثابت |
| `مكتبة_جراف_مفاتيح_جراف_روتليس_TEST_DIRS` | `pytest_impacted.graph_keys.Graph.ROOTLESS_TEST_DIRS` | ثابت |
| `مكتبة_جراف_مفاتيح_جراف_ونريسولفيد` | `pytest_impacted.graph_keys.Graph.UNRESOLVED` | ثابت |
| `مكتبة_جراف_مفاتيح_جراف_يمبورت_ROOTS` | `pytest_impacted.graph_keys.Graph.IMPORT_ROOTS` | ثابت |
| `مكتبة_جراف_مفاتيح_نود_PATH` | `pytest_impacted.graph_keys.Node.PATH` | ثابت |
| `مكتبة_جراف_مفاتيح_نود_TEST` | `pytest_impacted.graph_keys.Node.TEST` | ثابت |
| `مكتبة_جراف_مفاتيح_نود_بيتيست_بلوجين` | `pytest_impacted.graph_keys.Node.PYTEST_PLUGIN` | ثابت |
| `مكتبة_جراف_مفاتيح_نود_يكستيرنال` | `pytest_impacted.graph_keys.Node.EXTERNAL` | ثابت |
| `مكتبة_جراف_مفاتيح_يدج_RUNS_INIT` | `pytest_impacted.graph_keys.Edge.RUNS_INIT` | ثابت |
| `مكتبة_جراف_مفاتيح_يدج_اسوميد_ROOT` | `pytest_impacted.graph_keys.Edge.ASSUMED_ROOT` | ثابت |
| `مكتبة_جراف_مفاتيح_يدج_باسيدير` | `pytest_impacted.graph_keys.Edge.BASEDIR` | ثابت |
| `مكتبة_جيت_END_OF_خيارات` | `pytest_impacted.git.END_OF_OPTIONS` | ثابت |
| `مكتبة_جيت_GIT_افيلابل` | `pytest_impacted.git.GIT_AVAILABLE` | ثابت |
| `مكتبة_جيت_جيت_ستاتوس_ADDED` | `pytest_impacted.git.GitStatus.ADDED` | ثابت |
| `مكتبة_جيت_جيت_ستاتوس_TYPE_تشانج` | `pytest_impacted.git.GitStatus.TYPE_CHANGE` | ثابت |
| `مكتبة_جيت_جيت_ستاتوس_بيرينج_بروكين` | `pytest_impacted.git.GitStatus.PAIRING_BROKEN` | ثابت |
| `مكتبة_جيت_جيت_ستاتوس_ديليتيد` | `pytest_impacted.git.GitStatus.DELETED` | ثابت |
| `مكتبة_جيت_جيت_ستاتوس_ريناميد` | `pytest_impacted.git.GitStatus.RENAMED` | ثابت |
| `مكتبة_جيت_جيت_ستاتوس_كوبيد` | `pytest_impacted.git.GitStatus.COPIED` | ثابت |
| `مكتبة_جيت_جيت_ستاتوس_موديفيد` | `pytest_impacted.git.GitStatus.MODIFIED` | ثابت |
| `مكتبة_جيت_جيت_ستاتوس_ونكنون` | `pytest_impacted.git.GitStatus.UNKNOWN` | ثابت |
| `مكتبة_جيت_جيت_ستاتوس_ونميرجيد` | `pytest_impacted.git.GitStatus.UNMERGED` | ثابت |
| `مكتبة_خيارات_كيند_FLAG` | `pytest_impacted.options.Kind.FLAG` | ثابت |
| `مكتبة_خيارات_كيند_LIST` | `pytest_impacted.options.Kind.LIST` | ثابت |
| `مكتبة_خيارات_كيند_VALUE` | `pytest_impacted.options.Kind.VALUE` | ثابت |
| `مكتبة_خيارات_كيند_تشويك` | `pytest_impacted.options.Kind.CHOICE` | ثابت |
| `مكتبة_خيارات_ونيمباكتيد_SKIP` | `pytest_impacted.options.Unimpacted.SKIP` | ثابت |
| `مكتبة_خيارات_ونيمباكتيد_ديسيليكت` | `pytest_impacted.options.Unimpacted.DESELECT` | ثابت |
| `مكتبة_كلي_EXT_بريفيكس` | `pytest_impacted.cli.EXT_PREFIX` | ثابت |
| `مكتبة_موديس_جيت_نمط_برانتش` | `pytest_impacted.modes.GitMode.BRANCH` | ثابت |
| `مكتبة_موديس_جيت_نمط_ونستاجيد` | `pytest_impacted.modes.GitMode.UNSTAGED` | ثابت |
| `مكتبة_موديس_ينفاليداتيون_سكوب_بروجيكت` | `pytest_impacted.modes.InvalidationScope.PROJECT` | ثابت |
| `مكتبة_موديس_ينفاليداتيون_سكوب_ريبوسيتوري` | `pytest_impacted.modes.InvalidationScope.REPOSITORY` | ثابت |
| `مكتبة_نوع_فقط_ديبيست` | `pytest_impacted.type_only.DEEPEST` | ثابت |
| `مكتبة_يكستينسيونس_ENTRY_POINT_GROUP` | `pytest_impacted.extensions.ENTRY_POINT_GROUP` | ثابت |
| `مكتبة_يني_بيتيست_8_1` | `pytest_impacted.ini.PYTEST_8_1` | ثابت |
| `مكتبة_يني_بيتيست_9` | `pytest_impacted.ini.PYTEST_9` | ثابت |
| `مكتبة_يني_بيتيست_9_2` | `pytest_impacted.ini.PYTEST_9_2` | ثابت |

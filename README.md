# مكتبة bluesky_queueserver للغة APL

مكتبة bluesky_queueserver للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `bluesky_queueserver`.

## التثبيت

```
عمار مكتبة تحميل bluesky_queueserver
```

أو من داخل مشروعك:

```apl
استورد bluesky_queueserver
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `bluesky_queueserver`، فلازم تكون متسطبة:

```
pip install bluesky-queueserver
```

## الكلمات اللي بتضيفها

**228 عنصراً عربياً** (الدوال: 226، الثوابت: 2).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بلويسكي_كويويسيرفير_ماناجير_إعداد_بارس` | `bluesky_queueserver.manager.config.parse` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_إعداد_بارس_كونفيجس` | `bluesky_queueserver.manager.config.parse_configs` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_إعداد_بروفيل_اسم_إلى_ستارتوب_دير` | `bluesky_queueserver.manager.config.profile_name_to_startup_dir` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_إعداد_جلب_بروفيل_اسم_فروم_مسار` | `bluesky_queueserver.manager.config.get_profile_name_from_path` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_إعداد_ساف_سيتينجس_إلى_ملف` | `bluesky_queueserver.manager.config.save_settings_to_file` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_إعداد_ستشيماس_لودينج_إعداد_خطأ` | `bluesky_queueserver.manager.config_schemas.loading.ConfigError` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_إعداد_ستشيماس_لودينج_حمّل_ستشيما_فروم_يمل` | `bluesky_queueserver.manager.config_schemas.loading.load_schema_from_yml` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_إعداد_سيتينجس` | `bluesky_queueserver.manager.config.Settings` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_إعداد_سيتينجس_إلى_قاموس` | `bluesky_queueserver.manager.config.Settings.to_dict` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_إعداد_ميرج` | `bluesky_queueserver.manager.config.merge` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_إعداد_يكسباند_ينفيرونمينت_فاريابليس` | `bluesky_queueserver.manager.config.expand_environment_variables` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_انوتاتيون_مزخرف_باراميتير_انوتاتيون_مزخرف` | `bluesky_queueserver.manager.annotation_decorator.parameter_annotation_decorator` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_اوتبوت_ستريمينج_بوبليش_ZMQ_تدفق_اوتبوت` | `bluesky_queueserver.manager.output_streaming.PublishZMQStreamOutput` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_اوتبوت_ستريمينج_بوبليش_ZMQ_تدفق_اوتبوت_إيقاف` | `bluesky_queueserver.manager.output_streaming.PublishZMQStreamOutput.stop` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_اوتبوت_ستريمينج_بوبليش_ZMQ_تدفق_اوتبوت_بدء` | `bluesky_queueserver.manager.output_streaming.PublishZMQStreamOutput.start` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_اوتبوت_ستريمينج_بوش_معلومات_إلى_مسج_كويوي` | `bluesky_queueserver.manager.output_streaming.push_info_to_msg_queue` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_اوتبوت_ستريمينج_ريديريكت_اوتبوت_ستريمس` | `bluesky_queueserver.manager.output_streaming.redirect_output_streams` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_اوتبوت_ستريمينج_ريسيف_سيستيم_معلومات` | `bluesky_queueserver.manager.output_streaming.ReceiveSystemInfo` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_اوتبوت_ستريمينج_ريسيف_سيستيم_معلومات_اسينك` | `bluesky_queueserver.manager.output_streaming.ReceiveSystemInfoAsync` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_اوتبوت_ستريمينج_ريسيف_كونسول_اوتبوت` | `bluesky_queueserver.manager.output_streaming.ReceiveConsoleOutput` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_اوتبوت_ستريمينج_ريسيف_كونسول_اوتبوت_اسينك` | `bluesky_queueserver.manager.output_streaming.ReceiveConsoleOutputAsync` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_اوتبوت_ستريمينج_سيتوب_كونسول_اوتبوت_ريديريكتيون` | `bluesky_queueserver.manager.output_streaming.setup_console_output_redirection` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_اوتبوت_ستريمينج_قسيرفير_كونسول_مونيتور_كلي` | `bluesky_queueserver.manager.output_streaming.qserver_console_monitor_cli` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_اوتبوت_ستريمينج_كونسول_اوتبوت_تدفق` | `bluesky_queueserver.manager.output_streaming.ConsoleOutputStream` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_اوتبوت_ستريمينج_كونسول_اوتبوت_تدفق_اكتب` | `bluesky_queueserver.manager.output_streaming.ConsoleOutputStream.write` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بدء_ماناجير_بدء_ماناجير` | `bluesky_queueserver.manager.start_manager.start_manager` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بدء_ماناجير_عند_تيرم` | `bluesky_queueserver.manager.start_manager.AtTerm` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بدء_ماناجير_عند_تيرم_ريبلاك_سيجتيرم_هاندلير` | `bluesky_queueserver.manager.start_manager.AtTerm.replace_sigterm_handler` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بدء_ماناجير_عند_تيرم_ريجيستير` | `bluesky_queueserver.manager.start_manager.AtTerm.register` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بدء_ماناجير_واتشدوج_بروسيس` | `bluesky_queueserver.manager.start_manager.WatchdogProcess` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بدء_ماناجير_واتشدوج_بروسيس_شغّل` | `bluesky_queueserver.manager.start_manager.WatchdogProcess.run` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_تولس_امسح_ري_وركير_اكتيف` | `bluesky_queueserver.manager.profile_tools.clear_re_worker_active` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_تولس_امسح_يبيثون_نمط` | `bluesky_queueserver.manager.profile_tools.clear_ipython_mode` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_تولس_حمّل_ديفيسيس_فروم_هابي` | `bluesky_queueserver.manager.profile_tools.load_devices_from_happi` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_تولس_ضبط_ري_وركير_اكتيف` | `bluesky_queueserver.manager.profile_tools.set_re_worker_active` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_تولس_ضبط_وسير_نس` | `bluesky_queueserver.manager.profile_tools.set_user_ns` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_تولس_ضبط_يبيثون_نمط` | `bluesky_queueserver.manager.profile_tools.set_ipython_mode` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_تولس_هل_ري_وركير_اكتيف` | `bluesky_queueserver.manager.profile_tools.is_re_worker_active` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_تولس_هل_يبيثون_نمط` | `bluesky_queueserver.manager.profile_tools.is_ipython_mode` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_تولس_وسير_ناميسباك` | `bluesky_queueserver.manager.profile_tools.UserNamespace` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_تولس_وسير_ناميسباك_ضبط_وسير_ناميسباك` | `bluesky_queueserver.manager.profile_tools.UserNamespace.set_user_namespace` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_إنشاء_ديمو_يبيثون_بروفيل` | `bluesky_queueserver.manager.profile_ops.create_demo_ipython_profile` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_بريبار_بلان` | `bluesky_queueserver.manager.profile_ops.prepare_plan` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_بريبار_فونكتيون` | `bluesky_queueserver.manager.profile_ops.prepare_function` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_بلانس_فروم_نسباك` | `bluesky_queueserver.manager.profile_ops.plans_from_nspace` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_بيدانتيك_فاليدات_موديل` | `bluesky_queueserver.manager.profile_ops.pydantic_validate_model` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_بيدانتيك_كونستروكت_موديل_كلاس` | `bluesky_queueserver.manager.profile_ops.pydantic_construct_model_class` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_بيند_بلان_ارجومينتس` | `bluesky_queueserver.manager.profile_ops.bind_plan_arguments` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_تشيك_يف_فونكتيون_الويد` | `bluesky_queueserver.manager.profile_ops.check_if_function_allowed` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_جلب_افتراضي_ستارتوب_بروفيل` | `bluesky_queueserver.manager.profile_ops.get_default_startup_profile` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_جلب_افتراضي_ستارتوب_دير` | `bluesky_queueserver.manager.profile_ops.get_default_startup_dir` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_حدّث_يكسيستينج_بلانس_اند_ديفيسيس` | `bluesky_queueserver.manager.profile_ops.update_existing_plans_and_devices` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_حمّل_الويد_بلانس_اند_ديفيسيس` | `bluesky_queueserver.manager.profile_ops.load_allowed_plans_and_devices` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_حمّل_بروفيل_كوليكتيون` | `bluesky_queueserver.manager.profile_ops.load_profile_collection` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_حمّل_بروفيل_كوليكتيون_فروم_يبيثون` | `bluesky_queueserver.manager.profile_ops.load_profile_collection_from_ipython` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_حمّل_ستارتوب_سكريبت` | `bluesky_queueserver.manager.profile_ops.load_startup_script` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_حمّل_ستارتوب_مودول` | `bluesky_queueserver.manager.profile_ops.load_startup_module` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_حمّل_سكريبت_ينتو_يكسيستينج_نسباك` | `bluesky_queueserver.manager.profile_ops.load_script_into_existing_nspace` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_حمّل_وركير_ستارتوب_كود` | `bluesky_queueserver.manager.profile_ops.load_worker_startup_code` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_حمّل_وسير_جمّع_بيرميسيونس` | `bluesky_queueserver.manager.profile_ops.load_user_group_permissions` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_حمّل_يكسيستينج_بلانس_اند_ديفيسيس` | `bluesky_queueserver.manager.profile_ops.load_existing_plans_and_devices` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_ديفيسيس_فروم_نسباك` | `bluesky_queueserver.manager.profile_ops.devices_from_nspace` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_ساف_يكسيستينج_بلانس_اند_ديفيسيس` | `bluesky_queueserver.manager.profile_ops.save_existing_plans_and_devices` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_سكريبت_لودينج_خطأ` | `bluesky_queueserver.manager.profile_ops.ScriptLoadingError` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_صفّي_بلان_ديسكريبتيون` | `bluesky_queueserver.manager.profile_ops.filter_plan_description` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_فاليدات_بلان` | `bluesky_queueserver.manager.profile_ops.validate_plan` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_فاليدات_وسير_جمّع_بيرميسيونس` | `bluesky_queueserver.manager.profile_ops.validate_user_group_permissions` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_فورمات_نص_ديسكريبتيونس` | `bluesky_queueserver.manager.profile_ops.format_text_descriptions` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_كومبار_يكسيستينج_بلانس_اند_ديفيسيس` | `bluesky_queueserver.manager.profile_ops.compare_existing_plans_and_devices` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_كونستروكت_باراميتيرس` | `bluesky_queueserver.manager.profile_ops.construct_parameters` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_هل_بلان` | `bluesky_queueserver.manager.profile_ops.is_plan` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_هل_ديفيك` | `bluesky_queueserver.manager.profile_ops.is_device` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_يكستراكت_سكريبت_روت_مسار` | `bluesky_queueserver.manager.profile_ops.extract_script_root_path` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بروفيل_وبس_يكسيستينج_بلانس_اند_ديفيسيس_فروم_نسباك` | `bluesky_queueserver.manager.profile_ops.existing_plans_and_devices_from_nspace` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_أضف_باتش_إلى_كويوي` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.add_batch_to_queue` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_أضف_عنصر_إلى_كويوي` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.add_item_to_queue` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_إيقاف` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.stop` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_إيقاف_بيندينج_امسح` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.stop_pending_clear` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_إيقاف_بيندينج_ريتريف` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.stop_pending_retrieve` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_إيقاف_بيندينج_ساف` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.stop_pending_save` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_احذف_بول_ينتريس` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.delete_pool_entries` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_اسحب_عنصر_فروم_كويوي` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.pop_item_from_queue` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_اسحب_عنصر_فروم_كويوي_باتش` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.pop_item_from_queue_batch` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_امسح_كويوي` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.clear_queue` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_امسح_هيستوري` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.clear_history` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_اوتوستارت_نمط_امسح` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.autostart_mode_clear` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_اوتوستارت_نمط_ريتريف` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.autostart_mode_retrieve` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_اوتوستارت_نمط_ساف` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.autostart_mode_save` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_بدء` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.start` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_بروسيس_التالي_عنصر` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.process_next_item` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_تريم_هيستوري` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.trim_history` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_جديد_عنصر_ويد` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.new_item_uid` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_جلب_رونينج_عنصر_معلومات` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.get_running_item_info` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_جلب_عنصر` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.get_item` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_جلب_كويوي` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.get_queue` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_جلب_كويوي_حجم` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.get_queue_size` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_جلب_كويوي_فول` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.get_queue_full` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_جلب_هيستوري` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.get_history` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_جلب_هيستوري_حجم` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.get_history_size` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_ريبلاك_عنصر` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.replace_item` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_صفّي_عنصر_باراميتيرس` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.filter_item_parameters` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_ضبط_التالي_عنصر_اس_رونينج` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.set_next_item_as_running` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_ضبط_بروسيسيد_عنصر_اس_ستوبيد` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.set_processed_item_as_stopped` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_ضبط_بروسيسيد_عنصر_اس_كومبليتيد` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.set_processed_item_as_completed` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_ضبط_بلان_كويوي_نمط` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.set_plan_queue_mode` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_ضبط_جديد_عنصر_ويد` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.set_new_item_uuid` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_قفل_معلومات_امسح` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.lock_info_clear` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_قفل_معلومات_ريتريف` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.lock_info_retrieve` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_قفل_معلومات_ساف` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.lock_info_save` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_موف_باتش` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.move_batch` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_موف_عنصر` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.move_item` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_هل_عنصر_رونينج` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.is_item_running` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_وسير_جمّع_بيرميسيونس_امسح` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.user_group_permissions_clear` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_وسير_جمّع_بيرميسيونس_ريتريف` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.user_group_permissions_retrieve` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_كويوي_وبس_بلان_كويوي_وبيراتيونس_وسير_جمّع_بيرميسيونس_ساف` | `bluesky_queueserver.manager.plan_queue_ops.PlanQueueOperations.user_group_permissions_save` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_مونيتورينج_رد_نداء_ريجيستير_شغّل` | `bluesky_queueserver.manager.plan_monitoring.CallbackRegisterRun` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_مونيتورينج_رد_نداء_ريجيستير_شغّل_إيقاف` | `bluesky_queueserver.manager.plan_monitoring.CallbackRegisterRun.stop` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_مونيتورينج_رد_نداء_ريجيستير_شغّل_بدء` | `bluesky_queueserver.manager.plan_monitoring.CallbackRegisterRun.start` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_مونيتورينج_شغّل_قائمة` | `bluesky_queueserver.manager.plan_monitoring.RunList` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_مونيتورينج_شغّل_قائمة_أضف_شغّل` | `bluesky_queueserver.manager.plan_monitoring.RunList.add_run` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_مونيتورينج_شغّل_قائمة_امسح` | `bluesky_queueserver.manager.plan_monitoring.RunList.clear` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_مونيتورينج_شغّل_قائمة_جلب_سكان_يدس` | `bluesky_queueserver.manager.plan_monitoring.RunList.get_scan_ids` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_مونيتورينج_شغّل_قائمة_جلب_شغّل_قائمة` | `bluesky_queueserver.manager.plan_monitoring.RunList.get_run_list` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_مونيتورينج_شغّل_قائمة_جلب_ويدس` | `bluesky_queueserver.manager.plan_monitoring.RunList.get_uids` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_مونيتورينج_شغّل_قائمة_ديسابل` | `bluesky_queueserver.manager.plan_monitoring.RunList.disable` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_مونيتورينج_شغّل_قائمة_ضبط_شغّل_كلوسيد` | `bluesky_queueserver.manager.plan_monitoring.RunList.set_run_closed` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_مونيتورينج_شغّل_قائمة_هل_تشانجيد` | `bluesky_queueserver.manager.plan_monitoring.RunList.is_changed` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_مونيتورينج_شغّل_قائمة_هل_يمبتي` | `bluesky_queueserver.manager.plan_monitoring.RunList.is_empty` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_مونيتورينج_شغّل_قائمة_هل_ينابليد` | `bluesky_queueserver.manager.plan_monitoring.RunList.is_enabled` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_مونيتورينج_شغّل_قائمة_ينابل` | `bluesky_queueserver.manager.plan_monitoring.RunList.enable` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_بلان_مونيتورينج_واتشير_تدفق_ماناجير` | `bluesky_queueserver.manager.plan_monitoring.WatcherStreamManager` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_تاسك_ريسولتس_تاسك_ريسولتس` | `bluesky_queueserver.manager.task_results.TaskResults` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_تاسك_ريسولتس_تاسك_ريسولتس_أضف_رونينج_تاسك` | `bluesky_queueserver.manager.task_results.TaskResults.add_running_task` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_تاسك_ريسولتس_تاسك_ريسولتس_أضف_كومبليتيد_تاسك` | `bluesky_queueserver.manager.task_results.TaskResults.add_completed_task` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_تاسك_ريسولتس_تاسك_ريسولتس_احذف_رونينج_تاسك` | `bluesky_queueserver.manager.task_results.TaskResults.remove_running_task` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_تاسك_ريسولتس_تاسك_ريسولتس_امسح` | `bluesky_queueserver.manager.task_results.TaskResults.clear` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_تاسك_ريسولتس_تاسك_ريسولتس_امسح_رونينج_تاسكس` | `bluesky_queueserver.manager.task_results.TaskResults.clear_running_tasks` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_تاسك_ريسولتس_تاسك_ريسولتس_جلب_تاسك_معلومات` | `bluesky_queueserver.manager.task_results.TaskResults.get_task_info` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_تاسك_ريسولتس_تاسك_ريسولتس_كلين_كومبليتيد_تاسكس` | `bluesky_queueserver.manager.task_results.TaskResults.clean_completed_tasks` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_تسجيل_سيتوب_P_برينت_فور_تسجيل` | `bluesky_queueserver.manager.logging_setup.PPrintForLogging` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_تسجيل_سيتوب_سيتوب_لوجيرس` | `bluesky_queueserver.manager.logging_setup.setup_loggers` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_جسون_ربك_جسونربك_ريسبونس_ماناجير` | `bluesky_queueserver.manager.json_rpc.JSONRPCResponseManager` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_جسون_ربك_جسونربك_ريسبونس_ماناجير_أضف_ميثود` | `bluesky_queueserver.manager.json_rpc.JSONRPCResponseManager.add_method` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_جسون_ربك_جسونربك_ريسبونس_ماناجير_هاندل` | `bluesky_queueserver.manager.json_rpc.JSONRPCResponseManager.handle` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_جين_ليستس_جين_قائمة_من_بلانس_اند_ديفيسيس` | `bluesky_queueserver.manager.gen_lists.gen_list_of_plans_and_devices` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_جين_ليستس_جين_قائمة_من_بلانس_اند_ديفيسيس_كلي` | `bluesky_queueserver.manager.gen_lists.gen_list_of_plans_and_devices_cli` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_جين_ليستس_جين_ليستس` | `bluesky_queueserver.manager.gen_lists.GenLists` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_جين_ليستس_جين_ليستس_شغّل` | `bluesky_queueserver.manager.gen_lists.GenLists.run` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_Q_سيرفير_يكسيت_كوديس` | `bluesky_queueserver.manager.qserver_cli.QServerExitCodes` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_إنشاء_مسج` | `bluesky_queueserver.manager.qserver_cli.create_msg` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_بريبار_قسيرفير_اوتبوت` | `bluesky_queueserver.manager.qserver_cli.prepare_qserver_output` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_تشيك_رقم_من_باراميتيرس` | `bluesky_queueserver.manager.qserver_cli.check_number_of_parameters` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_ريس_ريكويست_نوت_سوبورتيد` | `bluesky_queueserver.manager.qserver_cli.raise_request_not_supported` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_فورمات_قائمة_اس_كوماند` | `bluesky_queueserver.manager.qserver_cli.format_list_as_command` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_قسيرفير` | `bluesky_queueserver.manager.qserver_cli.qserver` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_قسيرفير_امسح_قفل` | `bluesky_queueserver.manager.qserver_cli.qserver_clear_lock` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_قسيرفير_زمق_مفاتيح` | `bluesky_queueserver.manager.qserver_cli.qserver_zmq_keys` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_قسيرفير_قتكونسول` | `bluesky_queueserver.manager.qserver_cli.qserver_qtconsole` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_قسيرفير_كونسول` | `bluesky_queueserver.manager.qserver_cli.qserver_console` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_قسيرفير_كونسول_أساس` | `bluesky_queueserver.manager.qserver_cli.qserver_console_base` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_كوماند_باراميتير_خطأ` | `bluesky_queueserver.manager.qserver_cli.CommandParameterError` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_مسج_ري_باوس` | `bluesky_queueserver.manager.qserver_cli.msg_re_pause` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_مسج_فونكتيون_يكسيكوت` | `bluesky_queueserver.manager.qserver_cli.msg_function_execute` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_مسج_كويوي_أضف_حدّث` | `bluesky_queueserver.manager.qserver_cli.msg_queue_add_update` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_مسج_كويوي_إيقاف` | `bluesky_queueserver.manager.qserver_cli.msg_queue_stop` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_مسج_كويوي_اوتوستارت` | `bluesky_queueserver.manager.qserver_cli.msg_queue_autostart` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_مسج_كويوي_عنصر` | `bluesky_queueserver.manager.qserver_cli.msg_queue_item` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_مسج_كويوي_نمط` | `bluesky_queueserver.manager.qserver_cli.msg_queue_mode` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_مسج_هيستوري_امسح` | `bluesky_queueserver.manager.qserver_cli.msg_history_clear` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_يكستراكت_ديستيناتيون_ادريس` | `bluesky_queueserver.manager.qserver_cli.extract_destination_address` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_قسيرفير_كلي_يكستراكت_ساورك_ادريس` | `bluesky_queueserver.manager.qserver_cli.extract_source_address` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_ZMQ_كوم_سيند_اسينك` | `bluesky_queueserver.manager.comms.ZMQCommSendAsync` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_ZMQ_كوم_سيند_اسينك_أغلق` | `bluesky_queueserver.manager.comms.ZMQCommSendAsync.close` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_ZMQ_كوم_سيند_اسينك_جلب_لوب` | `bluesky_queueserver.manager.comms.ZMQCommSendAsync.get_loop` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_ZMQ_كوم_سيند_اسينك_سيند_ميساج` | `bluesky_queueserver.manager.comms.ZMQCommSendAsync.send_message` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_ZMQ_كوم_سيند_ثريدس` | `bluesky_queueserver.manager.comms.ZMQCommSendThreads` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_ZMQ_كوم_سيند_ثريدس_أغلق` | `bluesky_queueserver.manager.comms.ZMQCommSendThreads.close` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_ZMQ_كوم_سيند_ثريدس_سيند_ميساج` | `bluesky_queueserver.manager.comms.ZMQCommSendThreads.send_message` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_ZMQ_ينكودينج` | `bluesky_queueserver.manager.comms.ZMQEncoding` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_بروسيس_زمق_ينكودينج_اسم` | `bluesky_queueserver.manager.comms.process_zmq_encoding_name` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_بيب_جسون_ربك_ريسيف` | `bluesky_queueserver.manager.comms.PipeJsonRpcReceive` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_بيب_جسون_ربك_ريسيف_أضف_ميثود` | `bluesky_queueserver.manager.comms.PipeJsonRpcReceive.add_method` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_بيب_جسون_ربك_ريسيف_إيقاف` | `bluesky_queueserver.manager.comms.PipeJsonRpcReceive.stop` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_بيب_جسون_ربك_ريسيف_امسح_بوفير` | `bluesky_queueserver.manager.comms.PipeJsonRpcReceive.clear_buffer` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_بيب_جسون_ربك_ريسيف_بدء` | `bluesky_queueserver.manager.comms.PipeJsonRpcReceive.start` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_بيب_جسون_ربك_سيند_اسينك` | `bluesky_queueserver.manager.comms.PipeJsonRpcSendAsync` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_بيب_جسون_ربك_سيند_اسينك_إيقاف` | `bluesky_queueserver.manager.comms.PipeJsonRpcSendAsync.stop` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_بيب_جسون_ربك_سيند_اسينك_بدء` | `bluesky_queueserver.manager.comms.PipeJsonRpcSendAsync.start` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_بيب_جسون_ربك_سيند_اسينك_سيند_مسج` | `bluesky_queueserver.manager.comms.PipeJsonRpcSendAsync.send_msg` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_جينيرات_زمق_بوبليك_مفتاح` | `bluesky_queueserver.manager.comms.generate_zmq_public_key` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_جينيرات_زمق_مفاتيح` | `bluesky_queueserver.manager.comms.generate_zmq_keys` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_زمق_سينجل_ريكويست` | `bluesky_queueserver.manager.comms.zmq_single_request` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_سوبورتيد_زمق_ينكودينجس` | `bluesky_queueserver.manager.comms.supported_zmq_encodings` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_فاليدات_زمق_مفتاح` | `bluesky_queueserver.manager.comms.validate_zmq_key` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_فورمات_جسونربك_مسج` | `bluesky_queueserver.manager.comms.format_jsonrpc_msg` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_كوم_جسون_ربك_خطأ` | `bluesky_queueserver.manager.comms.CommJsonRpcError` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كومس_كوم_مهلة_خطأ` | `bluesky_queueserver.manager.comms.CommTimeoutError` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كونفيرسيونس_سبريدشيت_إلى_بلان_قائمة` | `bluesky_queueserver.manager.conversions.spreadsheet_to_plan_list` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_كونفيرسيونس_سيمبليفي_بلان_ديسكريبتيونس` | `bluesky_queueserver.manager.conversions.simplify_plan_descriptions` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_ماناجير_M_حالة` | `bluesky_queueserver.manager.manager.MState` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_ماناجير_شغّل_ينجين_ماناجير` | `bluesky_queueserver.manager.manager.RunEngineManager` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_ماناجير_شغّل_ينجين_ماناجير_زمق_سيرفير_كوم` | `bluesky_queueserver.manager.manager.RunEngineManager.zmq_server_comm` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_ماناجير_شغّل_ينجين_ماناجير_شغّل` | `bluesky_queueserver.manager.manager.RunEngineManager.run` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_ماناجير_شغّل_ينجين_ماناجير_ضبط_كويوي_إيقاف_بيندينج` | `bluesky_queueserver.manager.manager.RunEngineManager.set_queue_stop_pending` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_ماناجير_شغّل_ينجين_ماناجير_ضبط_كويوي_اوتوستارت_ينابليد` | `bluesky_queueserver.manager.manager.RunEngineManager.set_queue_autostart_enabled` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_ماناجير_شغّل_ينجين_ماناجير_فاليدات_عنصر_باتش` | `bluesky_queueserver.manager.manager.RunEngineManager.validate_item_batch` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_ماناجير_قفل_معلومات` | `bluesky_queueserver.manager.manager.LockInfo` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_ماناجير_قفل_معلومات_إلى_قاموس` | `bluesky_queueserver.manager.manager.LockInfo.to_dict` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_ماناجير_قفل_معلومات_إلى_نص` | `bluesky_queueserver.manager.manager.LockInfo.to_str` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_ماناجير_قفل_معلومات_امسح` | `bluesky_queueserver.manager.manager.LockInfo.clear` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_ماناجير_قفل_معلومات_تشيك_قفل_مفتاح` | `bluesky_queueserver.manager.manager.LockInfo.check_lock_key` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_ماناجير_قفل_معلومات_ضبط` | `bluesky_queueserver.manager.manager.LockInfo.set` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_ماناجير_قفل_معلومات_ضبط_يميرجينسي_قفل_مفتاح` | `bluesky_queueserver.manager.manager.LockInfo.set_emergency_lock_key` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_ماناجير_قفل_معلومات_فروم_قاموس` | `bluesky_queueserver.manager.manager.LockInfo.from_dict` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_ماناجير_قفل_معلومات_هل_ضبط` | `bluesky_queueserver.manager.manager.LockInfo.is_set` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_وتيلس_إلى_بولين` | `bluesky_queueserver.manager.utils.to_boolean` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_وتيلس_جينيرات_عشوائي_بورت` | `bluesky_queueserver.manager.utils.generate_random_port` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_وتيلس_صفّي_قاموس_حسب_بيرميتيد_مفاتيح` | `bluesky_queueserver.manager.utils.filter_dict_by_permitted_keys` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_وركير_E_حالة` | `bluesky_queueserver.manager.worker.EState` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_وركير_IP_كيرنيل_حالة` | `bluesky_queueserver.manager.worker.IPKernelState` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_وركير_بلان_يكسيك_حالة` | `bluesky_queueserver.manager.worker.PlanExecState` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_وركير_ريجيكتيد_خطأ` | `bluesky_queueserver.manager.worker.RejectedError` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_وركير_شغّل_ينجين_وركير` | `bluesky_queueserver.manager.worker.RunEngineWorker` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_وركير_شغّل_ينجين_وركير_شغّل` | `bluesky_queueserver.manager.worker.RunEngineWorker.run` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_وركير_يكسيك_خيار` | `bluesky_queueserver.manager.worker.ExecOption` | دالة |
| `بلويسكي_كويويسيرفير_ماناجير_إعداد_سيرفيك_كونفيجوراتيون_FILE_NAME` | `bluesky_queueserver.manager.config.SERVICE_CONFIGURATION_FILE_NAME` | ثابت |
| `بلويسكي_كويويسيرفير_ماناجير_وركير_افتراضي_RUN_فوريجراوند_TASKS_IN_سيبارات_ثريدس` | `bluesky_queueserver.manager.worker.DEFAULT_RUN_FOREGROUND_TASKS_IN_SEPARATE_THREADS` | ثابت |

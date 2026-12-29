Last updated: 2026-12-15

# مكتبة mixbox للغة APL

مكتبة mixbox للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `mixbox`.

## التثبيت

```
عمار مكتبة تحميل mixbox
```

أو من داخل مشروعك:

```apl
استورد mixbox
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `mixbox`، فلازم تكون متسطبة:

```
pip install mixbox
```

## الكلمات اللي بتضيفها

**230 عنصراً عربياً** (الدوال: 216، الثوابت: 14).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ميكسبوكس_بارسير_ونسوبورتيد_روت_يليمينت_خطأ` | `mixbox.parser.UnsupportedRootElementError` | دالة |
| `ميكسبوكس_بارسير_ونسوبورتيد_فيرسيون_خطأ` | `mixbox.parser.UnsupportedVersionError` | دالة |
| `ميكسبوكس_بارسير_ونكنون_فيرسيون_خطأ` | `mixbox.parser.UnknownVersionError` | دالة |
| `ميكسبوكس_بارسير_ينتيتي_بارسير` | `mixbox.parser.EntityParser` | دالة |
| `ميكسبوكس_بارسير_ينتيتي_بارسير_بارس_كسمل` | `mixbox.parser.EntityParser.parse_xml` | دالة |
| `ميكسبوكس_بارسير_ينتيتي_بارسير_بارس_كسمل_إلى_وبج` | `mixbox.parser.EntityParser.parse_xml_to_obj` | دالة |
| `ميكسبوكس_بارسير_ينتيتي_بارسير_جلب_فيرسيون` | `mixbox.parser.EntityParser.get_version` | دالة |
| `ميكسبوكس_بارسير_ينتيتي_بارسير_جلب_ينتيتي_كلاس` | `mixbox.parser.EntityParser.get_entity_class` | دالة |
| `ميكسبوكس_بارسير_ينتيتي_بارسير_سوبورتيد_تاجس` | `mixbox.parser.EntityParser.supported_tags` | دالة |
| `ميكسبوكس_بارسير_ينتيتي_بارسير_سوبورتيد_فيرسيونس` | `mixbox.parser.EntityParser.supported_versions` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_GDS_بارس_خطأ` | `mixbox.binding_utils.GDSParseError` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_بارسيكسمل` | `mixbox.binding_utils.parsexml_` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جد_اتر_قيمة` | `mixbox.binding_utils.find_attr_value_` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جلب_كل_نص` | `mixbox.binding_utils.get_all_text_` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير` | `mixbox.binding_utils.GeneratedsSuper` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_بارس_تاريخ` | `mixbox.binding_utils.GeneratedsSuper.gds_parse_date` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_بارس_تاريخ_ووقت` | `mixbox.binding_utils.GeneratedsSuper.gds_parse_datetime` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_بويلد_أي` | `mixbox.binding_utils.GeneratedsSuper.gds_build_any` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فاليدات_أساس_64` | `mixbox.binding_utils.GeneratedsSuper.gds_validate_base64` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فاليدات_بولين` | `mixbox.binding_utils.GeneratedsSuper.gds_validate_boolean` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فاليدات_بولين_قائمة` | `mixbox.binding_utils.GeneratedsSuper.gds_validate_boolean_list` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فاليدات_تاريخ` | `mixbox.binding_utils.GeneratedsSuper.gds_validate_date` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فاليدات_تاريخ_ووقت` | `mixbox.binding_utils.GeneratedsSuper.gds_validate_datetime` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فاليدات_داوبل` | `mixbox.binding_utils.GeneratedsSuper.gds_validate_double` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فاليدات_داوبل_قائمة` | `mixbox.binding_utils.GeneratedsSuper.gds_validate_double_list` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فاليدات_عشري` | `mixbox.binding_utils.GeneratedsSuper.gds_validate_float` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فاليدات_عشري_قائمة` | `mixbox.binding_utils.GeneratedsSuper.gds_validate_float_list` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فاليدات_نص` | `mixbox.binding_utils.GeneratedsSuper.gds_validate_string` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فاليدات_ينتيجير` | `mixbox.binding_utils.GeneratedsSuper.gds_validate_integer` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فاليدات_ينتيجير_قائمة` | `mixbox.binding_utils.GeneratedsSuper.gds_validate_integer_list` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فورمات_أساس_64` | `mixbox.binding_utils.GeneratedsSuper.gds_format_base64` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فورمات_بولين` | `mixbox.binding_utils.GeneratedsSuper.gds_format_boolean` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فورمات_بولين_قائمة` | `mixbox.binding_utils.GeneratedsSuper.gds_format_boolean_list` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فورمات_تاريخ` | `mixbox.binding_utils.GeneratedsSuper.gds_format_date` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فورمات_تاريخ_ووقت` | `mixbox.binding_utils.GeneratedsSuper.gds_format_datetime` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فورمات_داوبل` | `mixbox.binding_utils.GeneratedsSuper.gds_format_double` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فورمات_داوبل_قائمة` | `mixbox.binding_utils.GeneratedsSuper.gds_format_double_list` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فورمات_عشري` | `mixbox.binding_utils.GeneratedsSuper.gds_format_float` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فورمات_عشري_قائمة` | `mixbox.binding_utils.GeneratedsSuper.gds_format_float_list` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فورمات_نص` | `mixbox.binding_utils.GeneratedsSuper.gds_format_string` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فورمات_ينتيجير` | `mixbox.binding_utils.GeneratedsSuper.gds_format_integer` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_فورمات_ينتيجير_قائمة` | `mixbox.binding_utils.GeneratedsSuper.gds_format_integer_list` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جدس_نص_لوير` | `mixbox.binding_utils.GeneratedsSuper.gds_str_lower` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جلب_كلاس_وبج` | `mixbox.binding_utils.GeneratedsSuper.get_class_obj_` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جلب_مسار` | `mixbox.binding_utils.GeneratedsSuper.get_path_` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_جينيراتيدس_سوبير_جلب_مسار_قائمة` | `mixbox.binding_utils.GeneratedsSuper.get_path_list_` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_ريس_بارس_خطأ` | `mixbox.binding_utils.raise_parse_error` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_ساف_ينكودينج` | `mixbox.binding_utils.save_encoding` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_شو_يندينت` | `mixbox.binding_utils.showIndent` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_كوت_اتريب` | `mixbox.binding_utils.quote_attrib` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_كوت_بيثون` | `mixbox.binding_utils.quote_python` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_كوت_كسمل` | `mixbox.binding_utils.quote_xml` | دالة |
| `ميكسبوكس_تيبيدليست_تيبيد_قائمة` | `mixbox.typedlist.TypedList` | دالة |
| `ميكسبوكس_تيبيدليست_تيبيد_قائمة_أدرج` | `mixbox.typedlist.TypedList.insert` | دالة |
| `ميكسبوكس_داتاوتيلس_ريسولف_كلاس` | `mixbox.datautils.resolve_class` | دالة |
| `ميكسبوكس_داتاوتيلس_كلاسبروبيرتي` | `mixbox.datautils.classproperty` | دالة |
| `ميكسبوكس_داتاوتيلس_نيدكوارجس` | `mixbox.datautils.needkwargs` | دالة |
| `ميكسبوكس_داتاوتيلس_هل_تسلسل` | `mixbox.datautils.is_sequence` | دالة |
| `ميكسبوكس_داتاوتيلس_يمبورت_كلاس` | `mixbox.datautils.import_class` | دالة |
| `ميكسبوكس_داتيس_بارس_تاريخ` | `mixbox.dates.parse_date` | دالة |
| `ميكسبوكس_داتيس_بارس_تاريخ_ووقت` | `mixbox.dates.parse_datetime` | دالة |
| `ميكسبوكس_داتيس_سيرياليز_تاريخ` | `mixbox.dates.serialize_date` | دالة |
| `ميكسبوكس_داتيس_سيرياليز_تاريخ_ووقت` | `mixbox.dates.serialize_datetime` | دالة |
| `ميكسبوكس_داتيس_نو` | `mixbox.dates.now` | دالة |
| `ميكسبوكس_سيجنالس_ديسكونيكت` | `mixbox.signals.disconnect` | دالة |
| `ميكسبوكس_سيجنالس_ريسيفير` | `mixbox.signals.receiver` | دالة |
| `ميكسبوكس_سيجنالس_كونيكت` | `mixbox.signals.connect` | دالة |
| `ميكسبوكس_سيجنالس_يميت` | `mixbox.signals.emit` | دالة |
| `ميكسبوكس_فيلدس_CDATA_فيلد` | `mixbox.fields.CDATAField` | دالة |
| `ميكسبوكس_فيلدس_CDATA_فيلد_بيندينج_قيمة` | `mixbox.fields.CDATAField.binding_value` | دالة |
| `ميكسبوكس_فيلدس_بايتات_فيلد` | `mixbox.fields.BytesField` | دالة |
| `ميكسبوكس_فيلدس_بولين_فيلد` | `mixbox.fields.BooleanField` | دالة |
| `ميكسبوكس_فيلدس_تاريخ_فيلد` | `mixbox.fields.DateField` | دالة |
| `ميكسبوكس_فيلدس_تاريخ_فيلد_بيندينج_قيمة` | `mixbox.fields.DateField.binding_value` | دالة |
| `ميكسبوكس_فيلدس_تاريخ_فيلد_قاموس_قيمة` | `mixbox.fields.DateField.dict_value` | دالة |
| `ميكسبوكس_فيلدس_تاريخ_وقت_فيلد` | `mixbox.fields.DateTimeField` | دالة |
| `ميكسبوكس_فيلدس_تاريخ_وقت_فيلد_بيندينج_قيمة` | `mixbox.fields.DateTimeField.binding_value` | دالة |
| `ميكسبوكس_فيلدس_تاريخ_وقت_فيلد_قاموس_قيمة` | `mixbox.fields.DateTimeField.dict_value` | دالة |
| `ميكسبوكس_فيلدس_تيبيد_فيلد` | `mixbox.fields.TypedField` | دالة |
| `ميكسبوكس_فيلدس_تيبيد_فيلد_بيندينج_قيمة` | `mixbox.fields.TypedField.binding_value` | دالة |
| `ميكسبوكس_فيلدس_تيبيد_فيلد_تشيك_نوع` | `mixbox.fields.TypedField.check_type` | دالة |
| `ميكسبوكس_فيلدس_تيبيد_فيلد_قاموس_قيمة` | `mixbox.fields.TypedField.dict_value` | دالة |
| `ميكسبوكس_فيلدس_جد` | `mixbox.fields.find` | دالة |
| `ميكسبوكس_فيلدس_عشري_فيلد` | `mixbox.fields.FloatField` | دالة |
| `ميكسبوكس_فيلدس_لونج_فيلد` | `mixbox.fields.LongField` | دالة |
| `ميكسبوكس_فيلدس_نص_فيلد` | `mixbox.fields.TextField` | دالة |
| `ميكسبوكس_فيلدس_ونسيت` | `mixbox.fields.unset` | دالة |
| `ميكسبوكس_فيلدس_يتيرفيلدس` | `mixbox.fields.iterfields` | دالة |
| `ميكسبوكس_فيلدس_يد_فيلد` | `mixbox.fields.IdField` | دالة |
| `ميكسبوكس_فيلدس_يدريف_فيلد` | `mixbox.fields.IdrefField` | دالة |
| `ميكسبوكس_فيلدس_ينتيجير_فيلد` | `mixbox.fields.IntegerField` | دالة |
| `ميكسبوكس_فيندور_سيكس_أضف_موف` | `mixbox.vendor.six.add_move` | دالة |
| `ميكسبوكس_فيندور_سيكس_أضف_ميتاكلاس` | `mixbox.vendor.six.add_metaclass` | دالة |
| `ميكسبوكس_فيندور_سيكس_إنشاء_ونباوند_ميثود` | `mixbox.vendor.six.create_unbound_method` | دالة |
| `ميكسبوكس_فيندور_سيكس_احذف_موف` | `mixbox.vendor.six.remove_move` | دالة |
| `ميكسبوكس_فيندور_سيكس_اسيرت_ريجيكس` | `mixbox.vendor.six.assertRegex` | دالة |
| `ميكسبوكس_فيندور_سيكس_اسيرت_ريسيس_ريجيكس` | `mixbox.vendor.six.assertRaisesRegex` | دالة |
| `ميكسبوكس_فيندور_سيكس_اسيرت_عدد_يكوال` | `mixbox.vendor.six.assertCountEqual` | دالة |
| `ميكسبوكس_فيندور_سيكس_اسيرت_نوت_ريجيكس` | `mixbox.vendor.six.assertNotRegex` | دالة |
| `ميكسبوكس_فيندور_سيكس_ب` | `mixbox.vendor.six.b` | دالة |
| `ميكسبوكس_فيندور_سيكس_بيثون_2_ونيكود_كومباتيبل` | `mixbox.vendor.six.python_2_unicode_compatible` | دالة |
| `ميكسبوكس_فيندور_سيكس_جلب_ونباوند_فونكتيون` | `mixbox.vendor.six.get_unbound_function` | دالة |
| `ميكسبوكس_فيندور_سيكس_ريريس` | `mixbox.vendor.six.reraise` | دالة |
| `ميكسبوكس_فيندور_سيكس_ريس_فروم` | `mixbox.vendor.six.raise_from` | دالة |
| `ميكسبوكس_فيندور_سيكس_مودول_سيكس_موفيس_ورليب` | `mixbox.vendor.six.Module_six_moves_urllib` | دالة |
| `ميكسبوكس_فيندور_سيكس_مودول_سيكس_موفيس_ورليب_بارس` | `mixbox.vendor.six.Module_six_moves_urllib_parse` | دالة |
| `ميكسبوكس_فيندور_سيكس_مودول_سيكس_موفيس_ورليب_خطأ` | `mixbox.vendor.six.Module_six_moves_urllib_error` | دالة |
| `ميكسبوكس_فيندور_سيكس_مودول_سيكس_موفيس_ورليب_روبوتبارسير` | `mixbox.vendor.six.Module_six_moves_urllib_robotparser` | دالة |
| `ميكسبوكس_فيندور_سيكس_مودول_سيكس_موفيس_ورليب_ريسبونس` | `mixbox.vendor.six.Module_six_moves_urllib_response` | دالة |
| `ميكسبوكس_فيندور_سيكس_مودول_سيكس_موفيس_ورليب_ريكويست` | `mixbox.vendor.six.Module_six_moves_urllib_request` | دالة |
| `ميكسبوكس_فيندور_سيكس_موفيد_اتريبوت` | `mixbox.vendor.six.MovedAttribute` | دالة |
| `ميكسبوكس_فيندور_سيكس_موفيد_مودول` | `mixbox.vendor.six.MovedModule` | دالة |
| `ميكسبوكس_فيندور_سيكس_و` | `mixbox.vendor.six.u` | دالة |
| `ميكسبوكس_فيندور_سيكس_ويث_ميتاكلاس` | `mixbox.vendor.six.with_metaclass` | دالة |
| `ميكسبوكس_فيندور_سيكس_يتيرفالويس` | `mixbox.vendor.six.itervalues` | دالة |
| `ميكسبوكس_فيندور_سيكس_يتيركيس` | `mixbox.vendor.six.iterkeys` | دالة |
| `ميكسبوكس_فيندور_سيكس_يتيرليستس` | `mixbox.vendor.six.iterlists` | دالة |
| `ميكسبوكس_فيندور_سيكس_يتيريتيمس` | `mixbox.vendor.six.iteritems` | دالة |
| `ميكسبوكس_فيندور_سيكس_ينسور_بيناري` | `mixbox.vendor.six.ensure_binary` | دالة |
| `ميكسبوكس_فيندور_سيكس_ينسور_نص` | `mixbox.vendor.six.ensure_str` | دالة |
| `ميكسبوكس_فيندور_سيكس_ينسور_نص_2` | `mixbox.vendor.six.ensure_text` | دالة |
| `ميكسبوكس_كسمل_جلب_ستشيمالوك_أزواج` | `mixbox.xml.get_schemaloc_pairs` | دالة |
| `ميكسبوكس_كسمل_جلب_كسمل_بارسير` | `mixbox.xml.get_xml_parser` | دالة |
| `ميكسبوكس_كسمل_جلب_يتري` | `mixbox.xml.get_etree` | دالة |
| `ميكسبوكس_كسمل_جلب_يتري_روت` | `mixbox.xml.get_etree_root` | دالة |
| `ميكسبوكس_كسمل_ستريب_كداتا` | `mixbox.xml.strip_cdata` | دالة |
| `ميكسبوكس_كسمل_كداتا` | `mixbox.xml.cdata` | دالة |
| `ميكسبوكس_كسمل_هل_كداتا` | `mixbox.xml.is_cdata` | دالة |
| `ميكسبوكس_كسمل_هل_يتري` | `mixbox.xml.is_etree` | دالة |
| `ميكسبوكس_كسمل_هل_يليمينت` | `mixbox.xml.is_element` | دالة |
| `ميكسبوكس_كومبات_كسور` | `mixbox.compat.xor` | دالة |
| `ميكسبوكس_ناميسباسيس_بريفيكس_نوت_فاوند_خطأ` | `mixbox.namespaces.PrefixNotFoundError` | دالة |
| `ميكسبوكس_ناميسباسيس_تو_كثير_افتراضي_ناميسباسيس_خطأ` | `mixbox.namespaces.TooManyDefaultNamespacesError` | دالة |
| `ميكسبوكس_ناميسباسيس_جلب_ستشيمالوك_نص` | `mixbox.namespaces.get_schemaloc_string` | دالة |
| `ميكسبوكس_ناميسباسيس_جلب_فول_بريفيكس_طبّق` | `mixbox.namespaces.get_full_prefix_map` | دالة |
| `ميكسبوكس_ناميسباسيس_جلب_فول_ستشيمالوك_طبّق` | `mixbox.namespaces.get_full_schemaloc_map` | دالة |
| `ميكسبوكس_ناميسباسيس_جلب_فول_نس_طبّق` | `mixbox.namespaces.get_full_ns_map` | دالة |
| `ميكسبوكس_ناميسباسيس_جلب_كسملنس_نص` | `mixbox.namespaces.get_xmlns_string` | دالة |
| `ميكسبوكس_ناميسباسيس_دوبليكات_بريفيكس_خطأ` | `mixbox.namespaces.DuplicatePrefixError` | دالة |
| `ميكسبوكس_ناميسباسيس_ريجيستير_ناميسباك` | `mixbox.namespaces.register_namespace` | دالة |
| `ميكسبوكس_ناميسباسيس_كونفليكتينج_ستشيما_لوكاتيون_خطأ` | `mixbox.namespaces.ConflictingSchemaLocationError` | دالة |
| `ميكسبوكس_ناميسباسيس_لوكوب_اسم` | `mixbox.namespaces.lookup_name` | دالة |
| `ميكسبوكس_ناميسباسيس_لوكوب_بريفيكس` | `mixbox.namespaces.lookup_prefix` | دالة |
| `ميكسبوكس_ناميسباسيس_ماك_ناميسباك_سوبسيت_فروم_وريس` | `mixbox.namespaces.make_namespace_subset_from_uris` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك` | `mixbox.namespaces.Namespace` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط` | `mixbox.namespaces.NamespaceSet` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_أضف_بريفيكس` | `mixbox.namespaces.NamespaceSet.add_prefix` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_أضف_ناميسباك` | `mixbox.namespaces.NamespaceSet.add_namespace` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_أضف_ناميسباك_وري` | `mixbox.namespaces.NamespaceSet.add_namespace_uri` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_احذف_بريفيكس` | `mixbox.namespaces.NamespaceSet.remove_prefix` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_احذف_ناميسباك` | `mixbox.namespaces.NamespaceSet.remove_namespace` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_اسيرت_فاليد` | `mixbox.namespaces.NamespaceSet.assert_valid` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_بريفيريد_بريفيكس_فور_ناميسباك` | `mixbox.namespaces.NamespaceSet.preferred_prefix_for_namespace` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_بريفيكس_تكرار` | `mixbox.namespaces.NamespaceSet.prefix_iter` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_جلب_بريفيكس_وري_طبّق` | `mixbox.namespaces.NamespaceSet.get_prefix_uri_map` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_جلب_بريفيكسيس` | `mixbox.namespaces.NamespaceSet.get_prefixes` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_جلب_ستشيما_لوكاتيون` | `mixbox.namespaces.NamespaceSet.get_schema_location` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_جلب_ستشيمالوك_نص` | `mixbox.namespaces.NamespaceSet.get_schemaloc_string` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_جلب_كسملنس_نص` | `mixbox.namespaces.NamespaceSet.get_xmlns_string` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_جلب_وري_بريفيكس_طبّق` | `mixbox.namespaces.NamespaceSet.get_uri_prefix_map` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_جلب_وري_ستشيمالوك_طبّق` | `mixbox.namespaces.NamespaceSet.get_uri_schemaloc_map` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_سوبسيت` | `mixbox.namespaces.NamespaceSet.subset` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_ضبط_بريفيريد_بريفيكس_فور_ناميسباك` | `mixbox.namespaces.NamespaceSet.set_preferred_prefix_for_namespace` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_ضبط_ستشيما_لوكاتيون` | `mixbox.namespaces.NamespaceSet.set_schema_location` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_ناميسباك_فور_بريفيكس` | `mixbox.namespaces.NamespaceSet.namespace_for_prefix` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_هل_فاليد` | `mixbox.namespaces.NamespaceSet.is_valid` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_يحتوي_ناميسباك` | `mixbox.namespaces.NamespaceSet.contains_namespace` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_ضبط_يمبورت_فروم` | `mixbox.namespaces.NamespaceSet.import_from` | دالة |
| `ميكسبوكس_ناميسباسيس_ناميسباك_نوت_فاوند_خطأ` | `mixbox.namespaces.NamespaceNotFoundError` | دالة |
| `ميكسبوكس_ناميسباسيس_نو_بريفيكسيس_خطأ` | `mixbox.namespaces.NoPrefixesError` | دالة |
| `ميكسبوكس_ناميسباسيس_ينفاليد_ناميسباك_ضبط_خطأ` | `mixbox.namespaces.InvalidNamespaceSetError` | دالة |
| `ميكسبوكس_يدجين_ID_جينيراتور` | `mixbox.idgen.IDGenerator` | دالة |
| `ميكسبوكس_يدجين_ID_جينيراتور_إنشاء_يد` | `mixbox.idgen.IDGenerator.create_id` | دالة |
| `ميكسبوكس_يدجين_ID_جينيراتور_ريسيت` | `mixbox.idgen.IDGenerator.reset` | دالة |
| `ميكسبوكس_يدجين_إنشاء_يد` | `mixbox.idgen.create_id` | دالة |
| `ميكسبوكس_يدجين_تيمب_يد_ناميسباك` | `mixbox.idgen.temp_id_namespace` | دالة |
| `ميكسبوكس_يدجين_جلب_يد_ناميسباك` | `mixbox.idgen.get_id_namespace` | دالة |
| `ميكسبوكس_يدجين_جلب_يد_ناميسباك_بريفيكس` | `mixbox.idgen.get_id_namespace_prefix` | دالة |
| `ميكسبوكس_يدجين_ضبط_يد_ميثود` | `mixbox.idgen.set_id_method` | دالة |
| `ميكسبوكس_يدجين_ضبط_يد_ناميسباك` | `mixbox.idgen.set_id_namespace` | دالة |
| `ميكسبوكس_يدجين_ينفاليد_ميثود_خطأ` | `mixbox.idgen.InvalidMethodError` | دالة |
| `ميكسبوكس_يكسيبتيونس_يجنوريد` | `mixbox.exceptions.ignored` | دالة |
| `ميكسبوكس_ينتيتيس_ناميسباك_كوليكتور` | `mixbox.entities.NamespaceCollector` | دالة |
| `ميكسبوكس_ينتيتيس_ناميسباك_كوليكتور_جلب_ستشيما_لوكاتيون_نص` | `mixbox.entities.NamespaceCollector.get_schema_location_string` | دالة |
| `ميكسبوكس_ينتيتيس_ناميسباك_كوليكتور_جلب_كسملنس_نص` | `mixbox.entities.NamespaceCollector.get_xmlns_string` | دالة |
| `ميكسبوكس_ينتيتيس_ناميسباك_كوليكتور_حدّث` | `mixbox.entities.NamespaceCollector.update` | دالة |
| `ميكسبوكس_ينتيتيس_ناميسباك_كوليكتور_فيناليز` | `mixbox.entities.NamespaceCollector.finalize` | دالة |
| `ميكسبوكس_ينتيتيس_ناميسباك_كوليكتور_كوليكت` | `mixbox.entities.NamespaceCollector.collect` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي` | `mixbox.entities.Entity` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_إلى_جسون` | `mixbox.entities.Entity.to_json` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_إلى_قاموس` | `mixbox.entities.Entity.to_dict` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_إلى_كسمل` | `mixbox.entities.Entity.to_xml` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_إلى_وبج` | `mixbox.entities.Entity.to_obj` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_تيبيد_فيلدس` | `mixbox.entities.Entity.typed_fields` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_تيبيد_فيلدس_ويث_اترناميس` | `mixbox.entities.Entity.typed_fields_with_attrnames` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_فاكتوري` | `mixbox.entities.EntityFactory` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_فاكتوري_ديكتكي` | `mixbox.entities.EntityFactory.dictkey` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_فاكتوري_فروم_قاموس` | `mixbox.entities.EntityFactory.from_dict` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_فاكتوري_فروم_وبج` | `mixbox.entities.EntityFactory.from_obj` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_فاكتوري_وبجكي` | `mixbox.entities.EntityFactory.objkey` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_فاكتوري_ينتيتي_كلاس` | `mixbox.entities.EntityFactory.entity_class` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_فاكتوري_ينستانك` | `mixbox.entities.EntityFactory.instance` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_فروم_جسون` | `mixbox.entities.Entity.from_json` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_فروم_قاموس` | `mixbox.entities.Entity.from_dict` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_فروم_وبج` | `mixbox.entities.Entity.from_obj` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_قائمة` | `mixbox.entities.EntityList` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_قائمة_أدرج` | `mixbox.entities.EntityList.insert` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_قائمة_إلى_قائمة` | `mixbox.entities.EntityList.to_list` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_قائمة_إلى_قاموس` | `mixbox.entities.EntityList.to_dict` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_قائمة_فروم_قائمة` | `mixbox.entities.EntityList.from_list` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_قائمة_فروم_قاموس` | `mixbox.entities.EntityList.from_dict` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_قائمة_قائمة_فروم_وبجيكت` | `mixbox.entities.EntityList.list_from_object` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_قائمة_وبجيكت_فروم_قائمة` | `mixbox.entities.EntityList.object_from_list` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_قاموس_فروم_وبجيكت` | `mixbox.entities.Entity.dict_from_object` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_وبجيكت_فروم_قاموس` | `mixbox.entities.Entity.object_from_dict` | دالة |
| `ميكسبوكس_ينتيتيس_ينتيتي_يستيبيوف` | `mixbox.entities.Entity.istypeof` | دالة |
| `ميكسبوكس_بيندينج_وتيلس_CDATA_END` | `mixbox.binding_utils.CDATA_END` | ثابت |
| `ميكسبوكس_بيندينج_وتيلس_CDATA_START` | `mixbox.binding_utils.CDATA_START` | ثابت |
| `ميكسبوكس_بيندينج_وتيلس_TAG_XSI_TYPE` | `mixbox.binding_utils.TAG_XSI_TYPE` | ثابت |
| `ميكسبوكس_فيندور_سيكس_PY2` | `mixbox.vendor.six.PY2` | ثابت |
| `ميكسبوكس_فيندور_سيكس_PY3` | `mixbox.vendor.six.PY3` | ثابت |
| `ميكسبوكس_فيندور_سيكس_PY34` | `mixbox.vendor.six.PY34` | ثابت |
| `ميكسبوكس_فيندور_سيكس_أقصى_حجم` | `mixbox.vendor.six.MAXSIZE` | ثابت |
| `ميكسبوكس_كسمل_CDATA_END` | `mixbox.xml.CDATA_END` | ثابت |
| `ميكسبوكس_كسمل_CDATA_START` | `mixbox.xml.CDATA_START` | ثابت |
| `ميكسبوكس_كسمل_NS_XSI` | `mixbox.xml.NS_XSI` | ثابت |
| `ميكسبوكس_كسمل_TAG_XSI_TYPE` | `mixbox.xml.TAG_XSI_TYPE` | ثابت |
| `ميكسبوكس_كسمل_TAG_ستشيمالوكاتيون` | `mixbox.xml.TAG_SCHEMALOCATION` | ثابت |
| `ميكسبوكس_يدجين_ID_جينيراتور_ميثود_INT` | `mixbox.idgen.IDGenerator.METHOD_INT` | ثابت |
| `ميكسبوكس_يدجين_ID_جينيراتور_ميثود_UUID` | `mixbox.idgen.IDGenerator.METHOD_UUID` | ثابت |

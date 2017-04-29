with the hibernate 5.1.1, when the hibernate.hbm2ddl.auto is set to create/create-drop, hibernate will create the table according to the structure defined in the entity bean, but the columns are not created according to the orders.

The original definition is

___private final TreeMap<String, XProperty> persistentAttributeMap;_____

___private void collectPersistentAttributesUsingLocalAccessType( TreeMap<String, XProperty> persistentAttributeMap, Map<String,XProperty> persistentAttributesFromGetters, List fields, List getters)_____

___private void collectPersistentAttributesUsingClassLevelAccessType( TreeMap<String, XProperty> persistentAttributeMap, Map<String,XProperty> persistentAttributesFromGetters, List fields, List getters)_____

I create the same package org.hibernate.cfg in my workspace, and create my own PropertyContainer and Change the TreeMap to LinkedHashMap, then the columns are created with the orders I defined.

___private final LinkedHashMap<String, XProperty> persistentAttributeMap;___

___private void collectPersistentAttributesUsingLocalAccessType( Map<String, XProperty> persistentAttributeMap, Map<String,XProperty> persistentAttributesFromGetters, List fields, List getters)___

___collectPersistentAttributesUsingClassLevelAccessType( persistentAttributeMap, persistentAttributesFromGetters, fields, getters )___
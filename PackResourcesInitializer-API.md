# PackResourcesInitializer API

## Table of contents
[1. Prerequisites](#Prerequisites)<br>
[2. Intro](#Intro)<br>
[3. API](#API)<br>
&emsp;[3.1. Setting pack identifier](#31-Setting-pack-identifier)<br>
&emsp;[3.2. Setting pack profile](#32-Setting-pack-profile)<br>
&emsp;[3.3. Setting pack identifier](#33Setting-pack-resource)<br>
&emsp;[3.4. Setting pack identifier](#34-Setting-pack-dump-mode)<br>

## 1. Prerequisites
You will need to have an understanding of these concepts and methods to better understand the data generation section
- Respro registries
- Respro builders
- Initializers

## 2. Intro
This page explains and shows how to configure asset and data pack properties.

## 3. API
When the pack registration method is called on **ResproRegistry** class following methods are available for asset and data pack configuration
|#|Method name|Parameters|Mandatory|
|---|---|---|---|
|1|setPackId|ResourceLocation|X|
|2|setPackProfile|Consumer<PackProfileResourceInitializer>|X|
|3|setResource|Class\<Initializer\>, ResourceLocation, Consumer\<Initializer\>||
|4|setDumpMode|Boolean||

### 3.1. Setting pack identifier
This method is used to set the pack identifier that will be used to identify your resource pack within Minecraft. In case there is more than one pack for the same identifier, there will be issues with the pack not being correctly loaded.

### 3.2. Setting pack profile
Calling this method you will need to provide a consumer with an additional resource initializer - A pack profile initializer. This API will allow you to change the pack name, description, version, and other things.

API provided by the **PackProfileResourceInitializer**
|#|Method name|Parameters|Mandatory|
|---|---|---|---|
|2.1|setPackName|Consumer<StringResourceInitializer>|X|
|2.2|setPackIcon|Consumer<ImageResourceInitializer>||
|2.3|setPackSource|Consumer<StringResourceInitializer>||
|2.4|setPackMeta|Consumer<MetaResourceInitializer>||
|2.5|setPackInsertionPosition|Position||
|2.6|setAlwaysEnabled|Boolean||
|2.7|setPinned|Boolean||

### 3.3. Setting pack resource
This is one of the most important API points in Respro. It will be used for every resource generation and registration in asset or data packs. The first parameter in this method is a class for an initializer interface. This interface before must have been registered in ResproBuilders.

### 3.4. Setting pack dump mode







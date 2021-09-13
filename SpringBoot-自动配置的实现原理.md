### 1.@EnableAutoConfiguration
* AutoConfigurationImportSelector
* META-INF/spring.factories
* * org.springframework.boot.autoconfigure.EnableAutoConfiguration

### 2.自动配置的生效条件
* @ConditionalOnBean：当容器里有指定的bean时生效
* @ConditionalOnMissingBean：当容器里不存在指定bean时生效
* @ConditionalOnClass：当类路径下有指定类时生效
* @ConditionalOnMissingClass：当类路径下不存在指定类时生效
* @ConditionalOnProperty：指定的属性是否有指定的值，比如@ConditionalOnProperties(prefix=”xxx.xxx”, value=”enable”, matchIfMissing=true)，代表当xxx.xxx为enable时条件的布尔值为true，如果没有设置的情况下也为true。
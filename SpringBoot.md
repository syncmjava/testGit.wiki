* java "-Dspring.profiles.active=local" -jar build/libs/test-api-0.1.jar
* java -jar build/libs/test-api-0.1.jar --spring.profiles.active=local


org.springframework.beans.factory.config.MethodInvokingFactoryBean
org.springframework.boot.web.servlet.FilterRegistrationBean

import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;
import org.springframework.web.filter.CharacterEncodingFilter;
import org.springframework.web.filter.CorsFilter;
import org.springframework.web.filter.HiddenHttpMethodFilter;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

import org.aopalliance.intercept.MethodInterceptor;
import org.aopalliance.intercept.MethodInvocation;
import org.springframework.aop.support.DefaultPointcutAdvisor;
import org.springframework.aop.support.JdkRegexpMethodPointcut;
import org.springframework.context.i18n.LocaleContextHolder;

import org.springframework.boot.context.properties.NestedConfigurationProperty;
import org.springframework.web.filter.OncePerRequestFilter;

import com.fasterxml.jackson.databind.SerializerProvider;
import com.fasterxml.jackson.databind.ser.std.StdSerializer;

import org.springframework.boot.autoconfigure.AutoConfigureAfter;
# Spring PetClinic Upgrade Plan Summary

**Generated**: March 17, 2026  
**Session ID**: 20260317073333  
**Status**: Plan Approved - Ready for Execution

## Executive Summary

This document provides a comprehensive upgrade plan for the Spring PetClinic application to modernize it to the latest stable versions of Java and Spring Boot. The upgrade is **low-risk** and follows a proven, incremental approach.

### Current Configuration
- **Java Version**: 17
- **Spring Boot Version**: 3.5.6
- **Build Tools**: Maven 3.9.4 & Gradle (both with wrappers)
- **Database Support**: H2, MySQL, PostgreSQL
- **Key Frameworks**: Spring Boot, Spring Data JPA, Thymeleaf, Testcontainers

### Target Configuration  
- **Java Version**: 21 (LTS - Long Term Support)
- **Spring Boot Version**: 3.5.8 (Latest stable patch release)
- **Build Tools**: Maven 3.9.4 (no change needed)

### Upgrade Benefits

#### Java 21 Advantages
- **Performance**: Improved garbage collection and JIT compiler optimizations
- **Virtual Threads**: Project Loom support for lightweight concurrency (optional to enable)
- **Pattern Matching**: Enhanced switch expressions and record patterns
- **Security**: Latest security fixes and TLS improvements
- **Long-Term Support**: LTS release with extended support lifecycle

#### Spring Boot 3.5.8 Advantages
- **Bug Fixes**: Latest patches from the Spring Boot 3.5.x line
- **Security Updates**: Critical security vulnerabilities addressed
- **Dependency Updates**: Managed dependencies updated to compatible versions
- **Java 21 Optimization**: Full support for Java 21 features

## Project Analysis

### Technology Stack Assessment

The project is in excellent condition for this upgrade:

✅ **Already on Spring Boot 3.x** - No javax→jakarta migration needed  
✅ **Modern architecture** - Using Jakarta EE 9+ standards  
✅ **Well-tested** - Comprehensive test suite with Testcontainers  
✅ **Dual build support** - Both Maven and Gradle maintained  
✅ **Database abstraction** - Works with H2, MySQL, and PostgreSQL  
✅ **Quality tooling** - Checkstyle, Spring Java Format, JaCoCo coverage  

### Core Dependencies

| Component | Current | Target | Compatibility |
|-----------|---------|--------|---------------|
| Java | 17 | 21 | ✅ Forward compatible |
| Spring Boot | 3.5.6 | 3.5.8 | ✅ Patch release, no breaking changes |
| Spring Data JPA | 3.5.6 | 3.5.8 | ✅ Managed by Spring Boot |
| Thymeleaf | Managed | Managed | ✅ Fully compatible |
| H2 Database | Managed | Managed | ✅ Java 21 compatible |
| MySQL Connector | Managed | Managed | ✅ Java 21 compatible |
| PostgreSQL Driver | Managed | Managed | ✅ Java 21 compatible |
| Caffeine Cache | Managed | Managed | ✅ Fully compatible |
| Testcontainers | Managed | Managed | ✅ Java 21 compatible |
| Webjars (Bootstrap) | 5.3.8 | 5.3.8 | ✅ No change needed |
| Checkstyle | 11.1.0 | 11.1.0+ | ✅ Java 21 compatible |
| JaCoCo | 0.8.13 | 0.8.13+ | ✅ Java 21 compatible |
| GraalVM Native Plugin | 0.11.1 | 0.11.1 | ✅ Java 21 compatible |

### Available Development Tools

All required tools are already installed on the system:

- ✅ **Java 17** (C:\Program Files\Java\jdk-17.0.18) - For baseline testing
- ✅ **Java 21** (C:\Users\oreakinodidi\.jdk\jdk-21.0.8) - For upgraded build
- ✅ **Maven 3.9.4** (System installation)
- ✅ **Maven Wrapper** (.\mvnw.cmd) - Preferred for consistency
- ✅ **Gradle Wrapper** (.\gradlew.bat) - For verification

## Upgrade Strategy

### Approach: Incremental & Low-Risk

This upgrade follows a **6-step incremental approach**:

1. **Setup Environment** - Verify all tools available
2. **Setup Baseline** - Establish current build/test metrics
3. **Upgrade to Java 21** - Update Java version in build configs
4. **Upgrade Spring Boot to 3.5.8** - Update Spring Boot version
5. **Verify Build Tool Consistency** - Ensure Maven and Gradle both work
6. **Final Validation** - Comprehensive testing and quality checks

### Why This is Low-Risk

- ✅ **No breaking changes**: Java 17→21 and Spring Boot 3.5.6→3.5.8 are forward-compatible
- ✅ **Already on Jakarta EE**: No namespace migration (javax→jakarta) required
- ✅ **Patch release**: Spring Boot 3.5.8 is a minor update from 3.5.6
- ✅ **Managed dependencies**: All deps auto-upgrade via Spring Boot BOM
- ✅ **Proven compatibility**: Spring Boot 3.5.x fully supports Java 21
- ✅ **Reversible**: Git commits at each step allow easy rollback

## Step-by-Step Upgrade Plan

### Step 1: Setup Environment (5 minutes)
**Goal**: Verify all required JDK versions and build tools  
**Changes**: None - verification only  
**Risk**: None  

### Step 2: Setup Baseline (10 minutes)
**Goal**: Establish current compile and test results with Java 17  
**Changes**: None - run current build to document baseline  
**Risk**: None  
**Success Criteria**: Record compilation success and test pass rate

### Step 3: Upgrade to Java 21 (10 minutes)
**Goal**: Update Java version in build configurations  
**Changes**:
- Update `<java.version>17</java.version>` → `21` in pom.xml
- Update `JavaLanguageVersion.of(17)` → `of(21)` in build.gradle

**Risk**: Low - Java 21 is backward compatible with Java 17  
**Success Criteria**: Compilation succeeds with Java 21 (tests may temporarily fail)

### Step 4: Upgrade Spring Boot to 3.5.8 (10 minutes)
**Goal**: Update Spring Boot parent and plugin versions  
**Changes**:
- Update `spring-boot-starter-parent` version: `3.5.6` → `3.5.8` in pom.xml
- Update `org.springframework.boot` plugin: `3.5.6` → `3.5.8` in build.gradle

**Risk**: Very Low - Patch release with no breaking changes  
**Success Criteria**: Compilation succeeds, all deps resolve correctly

### Step 5: Verify Build Tool Consistency (10 minutes)
**Goal**: Ensure Maven and Gradle both produce successful builds  
**Changes**: None - verification only  
**Risk**: Low - Both build tools tested independently  
**Success Criteria**: Both Maven and Gradle create JAR artifacts successfully

### Step 6: Final Validation (15-30 minutes)
**Goal**: Achieve 100% test pass rate and validate all success criteria  
**Changes**: Fix any test failures discovered in previous steps  
**Risk**: Low - Most tests expected to pass without changes  
**Success Criteria**:
- ✅ Java 21 in use
- ✅ Spring Boot 3.5.8 in use
- ✅ All code compiles (main + test)
- ✅ 100% test pass rate (or ≥ baseline)
- ✅ All database profiles work (H2, MySQL, PostgreSQL)
- ✅ Checkstyle validation passes
- ✅ Test coverage report generated

**Total Estimated Time**: 60-80 minutes

## Potential Breaking Changes

### Expected: None ✅

This upgrade has **minimal breaking change risk**:

- ✅ Java 17→21 is backward compatible (no breaking language changes)
- ✅ Spring Boot 3.5.6→3.5.8 is a patch release (no API changes)
- ✅ Already using Jakarta EE (no javax→jakarta migration needed)
- ✅ All database drivers fully support Java 21
- ✅ All testing frameworks compatible

### Possible Issues (Low Probability)

| Issue | Probability | Impact | Mitigation |
|-------|-------------|--------|------------|
| JVM behavior changes in Java 21 | Low | Low | Test suite will catch any issues |
| Maven/Gradle sync issues | Very Low | Low | Both updated simultaneously |
| Test failures from timing/threading | Very Low | Low | Fix in Final Validation step |
| Checkstyle Java 21 syntax | Very Low | Low | Current version supports Java 21 |

## Testing Recommendations

### Comprehensive Testing Strategy

The final validation step includes:

#### 1. Compilation Testing
- ✅ Main source code compiles with Java 21
- ✅ Test source code compiles with Java 21  
- ✅ Maven build succeeds
- ✅ Gradle build succeeds

#### 2. Unit & Integration Testing
- ✅ Run full test suite with Java 21
- ✅ Achieve 100% test pass rate (or ≥ baseline)
- ✅ Test with H2 database (default profile)
- ✅ Test with MySQL via Testcontainers
- ✅ Test with PostgreSQL via Testcontainers

#### 3. Code Quality Validation
- ✅ Checkstyle validation passes
- ✅ Spring Java Format validation passes
- ✅ JaCoCo coverage report generated
- ✅ No new compiler warnings

#### 4. Build Artifact Verification
- ✅ Maven produces executable JAR
- ✅ Gradle produces executable JAR
- ✅ Both JARs include all dependencies
- ✅ Application starts successfully

#### 5. Database Compatibility Testing
```bash
# Test H2 (default)
.\mvnw.cmd test

# Test MySQL with Testcontainers
.\mvnw.cmd test -Dspring.profiles.active=mysql

# Test PostgreSQL with Testcontainers
.\mvnw.cmd test -Dspring.profiles.active=postgres
```

#### 6. Performance & Security Validation
- Monitor startup time with Java 21
- Review security scan results
- Validate GraalVM native image builds (if used)

## Key Challenges & Mitigations

### 1. Build Tool Synchronization
**Challenge**: Maintaining both Maven and Gradle configurations  
**Mitigation**: Update both in Step 4, verify both in Step 5  
**Risk Level**: Low

### 2. Multiple Database Support
**Challenge**: Verify H2, MySQL, and PostgreSQL all work  
**Mitigation**: Testcontainers handles real database testing  
**Risk Level**: Very Low (Spring Boot manages all drivers)

### 3. GraalVM Native Image
**Challenge**: Native compilation may need reflection config  
**Mitigation**: GraalVM 0.11.1 supports Java 21; defer if not used  
**Risk Level**: Low (only if native builds are used)

### 4. Java 21 Runtime Behavior
**Challenge**: Subtle JVM changes in Java 21  
**Mitigation**: Comprehensive test suite catches issues  
**Risk Level**: Very Low

## Success Criteria

The upgrade is considered successful when **ALL** of the following are met:

- ✅ **Java 21** verified in build output
- ✅ **Spring Boot 3.5.8** verified in dependency tree
- ✅ **Compilation** succeeds for main and test code
- ✅ **Tests** achieve 100% pass rate (or ≥ baseline)
- ✅ **Maven build** succeeds with Java 21
- ✅ **Gradle build** succeeds with Java 21
- ✅ **All database profiles** (H2, MySQL, PostgreSQL) functional
- ✅ **Checkstyle** validation passes
- ✅ **Coverage report** generated
- ✅ **No TODOs** or temporary workarounds remaining

## Rollback Strategy

If issues arise during execution:

1. **Per-Step Rollback**: Each step is committed to git independently
2. **Complete Rollback**: `git checkout <baseline-commit>`
3. **Partial Rollback**: Keep Spring Boot 3.5.8 upgrade, revert Java 21

Git commit structure:
```
Step 1: Setup Environment - Tools verified
Step 2: Setup Baseline - 45/45 tests passed
Step 3: Upgrade to Java 21 - Compile: SUCCESS, Tests: 42/45 passed
Step 4: Upgrade Spring Boot to 3.5.8 - Compile: SUCCESS, Tests: 43/45 passed
Step 5: Build Tool Consistency - Maven & Gradle: SUCCESS
Step 6: Final Validation - Compile: SUCCESS, Tests: 45/45 passed ✅
```

## Next Steps

### To Execute This Plan:

The upgrade plan has been **reviewed and approved**. The complete detailed plan is available at:

📄 **Full Plan**: `c:\CA_App_Mod\spring-petclinic\.github\java-upgrade\20260317073333\plan.md`

### Option 1: Automated Execution (Recommended)
Continue with the automated upgrade process which will:
- Execute each step systematically
- Run all verification commands
- Fix test failures in Final Validation
- Generate progress tracking in `progress.md`
- Create git commits after each step
- Generate final summary report

### Option 2: Manual Execution
Follow the steps in the detailed plan manually:
1. Review each step in `plan.md`
2. Make the specified changes
3. Run verification commands
4. Proceed to next step

### Post-Upgrade Activities

After successful upgrade:

1. **CVE Scan**: Scan dependencies for known vulnerabilities
2. **Coverage Review**: Review test coverage metrics
3. **Performance Testing**: Compare startup time and memory usage
4. **Documentation Update**: Update README with new versions
5. **CI/CD Update**: Update pipeline to use Java 21

## Risk Assessment

**Overall Risk Level**: ✅ **LOW**

| Factor | Assessment |
|--------|------------|
| Technical Complexity | Low - minor version updates |
| Breaking Changes | None expected |
| Rollback Difficulty | Easy - git revert |
| Test Coverage | High - comprehensive test suite |
| Team Experience | High - standard upgrade path |
| Time Required | 60-80 minutes |
| Production Impact | None - pre-production upgrade |

## Conclusion

This upgrade plan provides a **safe, proven path** to modernize the Spring PetClinic application to Java 21 and Spring Boot 3.5.8. The approach is:

- ✅ **Low-risk**: Backward-compatible changes only
- ✅ **Incremental**: Step-by-step with validation at each stage  
- ✅ **Reversible**: Git commits allow easy rollback
- ✅ **Comprehensive**: Testing across all database engines
- ✅ **Production-ready**: Full quality validation (Checkstyle, coverage)

**Recommendation**: Proceed with execution. The upgrade is straightforward and should complete successfully within 60-80 minutes.

---

**Plan Generated**: March 17, 2026  
**Session ID**: 20260317073333  
**Status**: ✅ Approved - Ready for Execution

# Test Plan and Results - The Hive Backend

**Project:** The Hive Backend  
**Version:** 1.0.0  
**Test Date:** December 20, 2025  
**Test Framework:** JUnit 5 + Mockito  

## Test Summary

| Metric | Value |
|--------|-------|
| **Total Tests** | 282 |
| **Passed** | 282 |
| **Failed** | 0 |
| **Errors** | 0 |
| **Skipped** | 0 |
| **Success Rate** | 100% |
| **Total Execution Time** | 5.429 seconds |

## Test Execution Commands

```bash
# Run all tests
cd backend && mvn clean test

# Generate HTML report
cd backend && mvn surefire-report:report

# View report at: backend/target/site/surefire-report.html
```

---

## 1. Security Module - JwtUtilTest (19 tests)

**Package:** `com.thehive.security`  
**Execution Time:** 3.540 seconds  

| # | Test Name | Status | Time (s) |
|---|-----------|--------|----------|
| 1 | `extractUserId_WithInvalidToken_ShouldThrowException` | ✅ PASS | 1.143 |
| 2 | `extractEmail_WithValidToken_ShouldExtractEmail` | ✅ PASS | 0.080 |
| 3 | `validateToken_WithValidToken_ShouldReturnTrue` | ✅ PASS | 0.003 |
| 4 | `validateToken_WithExpiredToken_ShouldReturnFalse` | ✅ PASS | 0.215 |
| 5 | `generateToken_WithSameInput_ShouldGenerateDifferentTokens` | ✅ PASS | 2.016 |
| 6 | `validateToken_WithTokenSignedWithDifferentKey_ShouldReturnFalse` | ✅ PASS | 0.003 |
| 7 | `validateToken_WithInvalidToken_ShouldReturnFalse` | ✅ PASS | 0.001 |
| 8 | `validateToken_WithValidToken_ShouldHaveCorrectExpiration` | ✅ PASS | 0.002 |
| 9 | `generateToken_WithDifferentUsers_ShouldGenerateDifferentTokens` | ✅ PASS | 0.002 |
| 10 | `extractClaim_WithValidToken_ShouldExtractCustomClaim` | ✅ PASS | 0.002 |
| 11 | `extractEmail_WithInvalidToken_ShouldThrowException` | ✅ PASS | 0.001 |
| 12 | `extractExpiration_WithInvalidToken_ShouldThrowException` | ✅ PASS | 0.001 |
| 13 | `extractExpiration_WithValidToken_ShouldExtractExpiration` | ✅ PASS | 0.001 |
| 14 | `validateToken_WithEmptyToken_ShouldReturnFalse` | ✅ PASS | 0.001 |
| 15 | `extractEmail_WithTokenContainingSpecialCharacters_ShouldExtractCorrectly` | ✅ PASS | 0.002 |
| 16 | `validateToken_WithWhitespaceToken_ShouldReturnFalse` | ✅ PASS | 0.001 |
| 17 | `generateToken_WithValidInput_ShouldGenerateToken` | ✅ PASS | 0.002 |
| 18 | `extractUserId_WithValidToken_ShouldExtractUserId` | ✅ PASS | 0.001 |
| 19 | `validateToken_WithNullToken_ShouldReturnFalse` | ✅ PASS | 0.000 |

---

## 2. Admin Service - AdminServiceTest (27 tests)

**Package:** `com.thehive.service`  
**Execution Time:** 0.747 seconds  

| # | Test Name | Status | Time (s) |
|---|-----------|--------|----------|
| 1 | `manageUser_WithInvalidAction_ShouldThrowException` | ✅ PASS | 0.559 |
| 2 | `manageUser_WithNonAdminUser_ShouldThrowException` | ✅ PASS | 0.004 |
| 3 | `resolveReport_WithDeactivateAction_ShouldDeactivateUser` | ✅ PASS | 0.027 |
| 4 | `getUserActions_WithReportAction_ShouldIncludeReportId` | ✅ PASS | 0.056 |
| 5 | `getReportsByStatus_WithResolvedStatus_ShouldReturnResolvedReports` | ✅ PASS | 0.004 |
| 6 | `getAllReports_WithValidAdmin_ShouldReturnAllReports` | ✅ PASS | 0.004 |
| 7 | `resolveReport_WithValidRequest_ShouldResolveReport` | ✅ PASS | 0.003 |
| 8 | `getUserActions_WithEmptyActions_ShouldReturnEmptyList` | ✅ PASS | 0.006 |
| 9 | `getAllUsers_WithValidAdmin_ShouldReturnAllUsers` | ✅ PASS | 0.009 |
| 10 | `manageUser_WithActivateAction_ShouldActivateUser` | ✅ PASS | 0.002 |
| 11 | `resolveReport_WithNonExistentReport_ShouldThrowException` | ✅ PASS | 0.003 |
| 12 | `manageUser_WithNonExistentUser_ShouldThrowException` | ✅ PASS | 0.003 |
| 13 | `getAllReports_WithEmptyRepository_ShouldReturnEmptyList` | ✅ PASS | 0.003 |
| 14 | `resolveReport_WithNoAction_ShouldNotModifyUser` | ✅ PASS | 0.002 |
| 15 | `getStatistics_WithDeactivatedUsers_ShouldCountCorrectly` | ✅ PASS | 0.010 |
| 16 | `resolveReport_WithNonAdminUser_ShouldThrowException` | ✅ PASS | 0.003 |
| 17 | `resolveReport_WithWarnAction_ShouldWarnUser` | ✅ PASS | 0.002 |
| 18 | `getReportById_WithInvalidId_ShouldThrowException` | ✅ PASS | 0.003 |
| 19 | `getUserActions_WithValidAdmin_ShouldReturnUserActions` | ✅ PASS | 0.002 |
| 20 | `manageUser_WithNonExistentAdmin_ShouldThrowException` | ✅ PASS | 0.003 |
| 21 | `getReportsByStatus_WithOpenStatus_ShouldReturnOpenReports` | ✅ PASS | 0.001 |
| 22 | `resolveReport_WithInvalidAction_ShouldThrowException` | ✅ PASS | 0.002 |
| 23 | `getAllUsers_WithEmptyRepository_ShouldReturnEmptyList` | ✅ PASS | 0.002 |
| 24 | `getStatistics_WithValidAdmin_ShouldReturnStatistics` | ✅ PASS | 0.003 |
| 25 | `manageUser_WithWarnAction_ShouldIncrementWarningCount` | ✅ PASS | 0.005 |
| 26 | `getReportById_WithValidId_ShouldReturnReport` | ✅ PASS | 0.002 |
| 27 | `manageUser_WithDeactivateAction_ShouldDeactivateUser` | ✅ PASS | 0.002 |

---

## 3. Authentication Service - AuthServiceTest (23 tests)

**Package:** `com.thehive.service`  
**Execution Time:** 0.301 seconds  

| # | Test Name | Status | Time (s) |
|---|-----------|--------|----------|
| 1 | `getCurrentUser_WithWarnedStatusAndExpiredWarnings_ShouldResetToActive` | ✅ PASS | 0.192 |
| 2 | `getCurrentUser_WithValidUserId_ShouldSucceed` | ✅ PASS | 0.002 |
| 3 | `getUserById_WithInvalidUserId_ShouldThrowException` | ✅ PASS | 0.005 |
| 4 | `login_WithDeactivatedAccount_ShouldThrowException` | ✅ PASS | 0.009 |
| 5 | `updateProfile_WithValidUserId_ShouldUpdateName` | ✅ PASS | 0.009 |
| 6 | `getUserById_WithValidUserId_ShouldSucceed` | ✅ PASS | 0.003 |
| 7 | `getCurrentUser_WithInvalidUserId_ShouldThrowException` | ✅ PASS | 0.004 |
| 8 | `getCurrentUser_WithWarnedStatusAndActiveWarnings_ShouldStayWarned` | ✅ PASS | 0.003 |
| 9 | `getCurrentUser_WithActiveStatus_ShouldNotCheckWarnings` | ✅ PASS | 0.002 |
| 10 | `convertToDTO_WithTransactions_ShouldCalculateHoursCorrectly` | ✅ PASS | 0.003 |
| 11 | `login_WithWrongPassword_ShouldThrowException` | ✅ PASS | 0.002 |
| 12 | `updateProfile_WithValidUserId_ShouldUpdateLocationFields` | ✅ PASS | 0.002 |
| 13 | `updateProfile_WithNullFields_ShouldNotUpdateFields` | ✅ PASS | 0.003 |
| 14 | `login_WithValidCredentials_ShouldSucceed` | ✅ PASS | 0.014 |
| 15 | `updateProfile_WithValidUserId_ShouldUpdateBio` | ✅ PASS | 0.003 |
| 16 | `register_ShouldAwardNewcomerBadge` | ✅ PASS | 0.006 |
| 17 | `updateProfile_WithValidUserId_ShouldUpdateAvatarUrl` | ✅ PASS | 0.003 |
| 18 | `getCurrentUser_WithWarnedStatusAndMixedWarnings_ShouldStayWarned` | ✅ PASS | 0.002 |
| 19 | `updateProfile_WithInvalidUserId_ShouldThrowException` | ✅ PASS | 0.004 |
| 20 | `login_WithNonExistentEmail_ShouldThrowException` | ✅ PASS | 0.003 |
| 21 | `updateProfile_WithValidUserId_ShouldUpdateMultipleFields` | ✅ PASS | 0.002 |
| 22 | `register_WithNewEmail_ShouldSucceed` | ✅ PASS | 0.004 |
| 23 | `register_WithExistingEmail_ShouldThrowException` | ✅ PASS | 0.004 |

---

## 4. Badge Service - BadgeServiceTest (15 tests)

**Package:** `com.thehive.service`  
**Execution Time:** 0.104 seconds  

| # | Test Name | Status | Time (s) |
|---|-----------|--------|----------|
| 1 | `checkAndAwardBadges_EdgeCase_With9CompletedHandshakes_ShouldAwardCommunityHelperBadge` | ✅ PASS | 0.075 |
| 2 | `checkAndAwardBadges_EdgeCase_With49CompletedHandshakes_ShouldAwardVeteranBadge` | ✅ PASS | 0.001 |
| 3 | `checkAndAwardBadges_With25CompletedHandshakes_ShouldAwardVeteranBadge` | ✅ PASS | 0.002 |
| 4 | `checkAndAwardBadges_With100CompletedHandshakes_ShouldStillAwardChampionBadge` | ✅ PASS | 0.002 |
| 5 | `checkAndAwardBadges_WithZeroCompletedHandshakes_ShouldAwardNewcomerBadge` | ✅ PASS | 0.002 |
| 6 | `awardNewcomerBadge_ShouldAwardNewcomerBadge` | ✅ PASS | 0.002 |
| 7 | `checkAndAwardBadges_EdgeCase_With2CompletedHandshakes_ShouldAwardNewcomerBadge` | ✅ PASS | 0.001 |
| 8 | `awardSingleBadge_WhenBadgeDoesNotExist_ShouldNotAwardAndLogWarning` | ✅ PASS | 0.001 |
| 9 | `checkAndAwardBadges_EdgeCase_With24CompletedHandshakes_ShouldAwardActiveMemberBadge` | ✅ PASS | 0.002 |
| 10 | `checkAndAwardBadges_With10CompletedHandshakes_ShouldAwardActiveMemberBadge` | ✅ PASS | 0.001 |
| 11 | `checkAndAwardBadges_With3CompletedHandshakes_ShouldAwardCommunityHelperBadge` | ✅ PASS | 0.001 |
| 12 | `awardSingleBadge_ShouldRemovePreviousBadgesBeforeAwardingNew` | ✅ PASS | 0.002 |
| 13 | `awardSingleBadge_WhenUserAlreadyHasBadge_ShouldNotAwardAgain` | ✅ PASS | 0.001 |
| 14 | `checkAndAwardBadges_With50CompletedHandshakes_ShouldAwardChampionBadge` | ✅ PASS | 0.002 |
| 15 | `checkAndAwardBadges_WhenUpgradingBadge_ShouldReplaceOldWithNew` | ✅ PASS | 0.002 |

---

## 5. Forum Service - ForumServiceTest (23 tests)

**Package:** `com.thehive.service`  
**Execution Time:** 0.108 seconds  

| # | Test Name | Status | Time (s) |
|---|-----------|--------|----------|
| 1 | `getAllTopics_ShouldReturnListOfTopicDTOs` | ✅ PASS | 0.060 |
| 2 | `getTopicById_ShouldReturnTopicDTO_WhenTopicExists` | ✅ PASS | 0.002 |
| 3 | `convertToAuthorDTO_ShouldUseDatabaseBadgeWhenAvailable` | ✅ PASS | 0.003 |
| 4 | `deleteTopic_ShouldDeleteTopic_WhenTopicExists` | ✅ PASS | 0.001 |
| 5 | `convertToTopicDTO_ShouldTruncatePreviewAt150Characters` | ✅ PASS | 0.002 |
| 6 | `getAllTopics_ShouldReturnEmptyListWhenNoTopics` | ✅ PASS | 0.001 |
| 7 | `getPostsByTopicId_ShouldReturnListOfPostDTOs` | ✅ PASS | 0.005 |
| 8 | `createPost_ShouldThrowException_WhenTopicNotFound` | ✅ PASS | 0.003 |
| 9 | `deletePost_ShouldDeletePost_WhenPostExists` | ✅ PASS | 0.001 |
| 10 | `convertToTopicDTO_ShouldCalculatePostCountCorrectly` | ✅ PASS | 0.001 |
| 11 | `deletePost_ShouldThrowException_WhenPostNotFound` | ✅ PASS | 0.002 |
| 12 | `createTopic_ShouldThrowException_WhenUserNotFound` | ✅ PASS | 0.002 |
| 13 | `convertToAuthorDTO_ShouldUseDefaultBadgeWhenNoBadgesInDatabase` | ✅ PASS | 0.001 |
| 14 | `createTopic_ShouldCreateTopicWithInitialPost_WhenContentProvided` | ✅ PASS | 0.001 |
| 15 | `getTopicById_ShouldThrowException_WhenTopicNotFound` | ✅ PASS | 0.001 |
| 16 | `createPost_ShouldThrowException_WhenUserNotFound` | ✅ PASS | 0.003 |
| 17 | `deleteTopic_ShouldThrowException_WhenTopicNotFound` | ✅ PASS | 0.001 |
| 18 | `convertToTopicDTO_ShouldNotTruncateShortPreview` | ✅ PASS | 0.001 |
| 19 | `convertToAuthorDTO_ShouldUseEmailWhenNameIsNull` | ✅ PASS | 0.001 |
| 20 | `convertToTopicDTO_ShouldFindLastActivityFromLatestPost` | ✅ PASS | 0.001 |
| 21 | `createTopic_ShouldCreateTopicWithoutPost_WhenContentNotProvided` | ✅ PASS | 0.001 |
| 22 | `createPost_ShouldCreatePostAndUpdateTopicTimestamp` | ✅ PASS | 0.001 |
| 23 | `getPostsByTopicId_ShouldReturnEmptyList_WhenNoPosts` | ✅ PASS | 0.000 |

---

## 6. Handshake Service - HandshakeServiceTest (54 tests)

**Package:** `com.thehive.service`  
**Execution Time:** 0.187 seconds  

| # | Test Name | Status | Time (s) |
|---|-----------|--------|----------|
| 1 | `confirmHandshake_SeekerCannotSetDate` | ✅ PASS | 0.054 |
| 2 | `cancelHandshake_UserNotPartOfHandshake` | ✅ PASS | 0.002 |
| 3 | `getHandshakesByOfferId_EmptyList_WhenNoHandshakesExist` | ✅ PASS | 0.002 |
| 4 | `cancelHandshake_CannotCancelIfCompleted` | ✅ PASS | 0.002 |
| 5 | `getUserRatings_EmptyList_WhenUserHasNoRatings` | ✅ PASS | 0.005 |
| 6 | `canRate_ReturnsFalseBeforeCompletionDate` | ✅ PASS | 0.002 |
| 7 | `createRating_BeforeCompletionDate` | ✅ PASS | 0.003 |
| 8 | `confirmHandshake_HandshakeNotFound` | ✅ PASS | 0.003 |
| 9 | `cancelHandshake_ProviderCancelsAfterSeekerConfirmed_Success` | ✅ PASS | 0.002 |
| 10 | `createHandshake_Request_CorrectRoleAssignment` | ✅ PASS | 0.005 |
| 11 | `createHandshake_OfferNotFound` | ✅ PASS | 0.002 |
| 12 | `getHandshakesByRequestId_EmptyList_WhenNoHandshakesExist` | ✅ PASS | 0.001 |
| 13 | `getUserRatings_IncludesServiceInfo_WhenHandshakeHasOffer` | ✅ PASS | 0.002 |
| 14 | `createRating_BothUsersRated_ShouldCheckAndAwardBadges` | ✅ PASS | 0.004 |
| 15 | `cancelHandshake_HandshakeNotFound` | ✅ PASS | 0.002 |
| 16 | `confirmHandshake_PastDateRejected` | ✅ PASS | 0.002 |
| 17 | `getHandshakeById_UserNotAuthorized` | ✅ PASS | 0.003 |
| 18 | `canRate_ReturnsTrueAfterCompletionDate` | ✅ PASS | 0.001 |
| 19 | `createHandshake_Offer_CorrectRoleAssignment` | ✅ PASS | 0.003 |
| 20 | `getHandshakesByOfferId_ConvertsToDTO_WithCorrectUserContext` | ✅ PASS | 0.001 |
| 21 | `createHandshake_Success` | ✅ PASS | 0.002 |
| 22 | `canRate_ReturnsFalseIfAlreadyRated` | ✅ PASS | 0.001 |
| 23 | `confirmHandshake_ProviderCannotChangeDateAfterSeekerConfirms` | ✅ PASS | 0.002 |
| 24 | `createRating_BothUsersRated_StatusChangesToCompleted_ForOffer` | ✅ PASS | 0.002 |
| 25 | `getUserRatings_SetsRateeRoleAsProvider_ForRequestHandshake` | ✅ PASS | 0.001 |
| 26 | `getHandshakeById_Success` | ✅ PASS | 0.002 |
| 27 | `createRating_AlreadyRated` | ✅ PASS | 0.002 |
| 28 | `createHandshake_HandshakeAlreadyExists` | ✅ PASS | 0.003 |
| 29 | `cancelHandshake_CannotCancelIfNotPending` | ✅ PASS | 0.002 |
| 30 | `getUserConfirmedHandshakes_Success` | ✅ PASS | 0.002 |
| 31 | `getHandshakesByRequestId_ConvertsToDTO_WithCorrectUserContext` | ✅ PASS | 0.001 |
| 32 | `cancelHandshake_CannotCancelIfAlreadyCancelled` | ✅ PASS | 0.001 |
| 33 | `cancelHandshake_CannotCancelIfBothConfirmed` | ✅ PASS | 0.001 |
| 34 | `getUserRatings_SetsRateeRoleAsSeeker_WhenRateeIsHandshakeSeeker` | ✅ PASS | 0.002 |
| 35 | `createRating_BothUsersRated_StatusChangesToCompleted_ForRequest` | ✅ PASS | 0.002 |
| 36 | `getUserPendingHandshakes_Success` | ✅ PASS | 0.002 |
| 37 | `cancelHandshake_SeekerCancels_Success` | ✅ PASS | 0.002 |
| 38 | `confirmHandshake_BothConfirm` | ✅ PASS | 0.002 |
| 39 | `getUserRatings_IncludesServiceInfo_WhenHandshakeHasRequest` | ✅ PASS | 0.001 |
| 40 | `getUserRatings_ConvertsRatingToDTO_WithAllFields` | ✅ PASS | 0.001 |
| 41 | `confirmHandshake_UserNotPartOfHandshake` | ✅ PASS | 0.001 |
| 42 | `getUserRatings_SetsRateeRoleAsProvider_WhenRateeIsHandshakeProvider` | ✅ PASS | 0.001 |
| 43 | `getHandshakeById_NotFound` | ✅ PASS | 0.001 |
| 44 | `createRating_Success` | ✅ PASS | 0.001 |
| 45 | `cancelHandshake_ProviderCancels_Success` | ✅ PASS | 0.002 |
| 46 | `getUserRatings_SetsRateeRoleAsSeeker_ForRequestHandshake` | ✅ PASS | 0.002 |
| 47 | `getUserHandshakes_Success` | ✅ PASS | 0.002 |
| 48 | `getUserRatings_Success_ReturnsListOfRatings` | ✅ PASS | 0.002 |
| 49 | `confirmHandshake_ProviderCanChangeDateBeforeSeekerConfirms` | ✅ PASS | 0.002 |
| 50 | `getUserRatings_HandlesNullComment` | ✅ PASS | 0.001 |
| 51 | `confirmHandshake_SeekerConfirms` | ✅ PASS | 0.002 |
| 52 | `cancelHandshake_SeekerCancelsAfterProviderConfirmed_Success` | ✅ PASS | 0.002 |
| 53 | `createHandshake_InsufficientBalance_ThrowsExceptionForOffer` | ✅ PASS | 0.003 |
| 54 | `createHandshake_Request_NoBalanceCheckRequired` | ✅ PASS | 0.002 |

---

## 7. Marketplace Service - MarketplaceServiceTest (78 tests)

**Package:** `com.thehive.service`  
**Execution Time:** 0.294 seconds  

| # | Test Name | Status | Time (s) |
|---|-----------|--------|----------|
| 1 | `createQuestionForService_ShouldCreateQuestionForOffer` | ✅ PASS | 0.099 |
| 2 | `createRequest_ShouldCreateNewTagsWhenNotExist` | ✅ PASS | 0.007 |
| 3 | `createQuestionForService_ShouldThrowException_WhenContentIsWhitespace` | ✅ PASS | 0.002 |
| 4 | `getRequestById_ShouldThrowException_WhenRequestNotFound` | ✅ PASS | 0.003 |
| 5 | `getUserServices_ShouldReturnOnlyOffers` | ✅ PASS | 0.002 |
| 6 | `getOfferById_ShouldReturnOfferDTO_WhenOfferExists` | ✅ PASS | 0.005 |
| 7 | `getAllOffers_ShouldHandleOffersWithMultipleTags` | ✅ PASS | 0.003 |
| 8 | `getActiveServices_ShouldExpireMultipleServicesAtOnce` | ✅ PASS | 0.005 |
| 9 | `createAnswerForQuestion_ShouldThrowException_WhenContentIsEmpty` | ✅ PASS | 0.003 |
| 10 | `getRatingsForService_ShouldThrowException_WhenServiceNotFound` | ✅ PASS | 0.003 |
| 11 | `deactivateOffer_WithPendingHandshakes_ShouldThrowException` | ✅ PASS | 0.003 |
| 12 | `convertToAuthorDTO_ShouldUseDatabaseBadgeWhenAvailable` | ✅ PASS | 0.002 |
| 13 | `createAnswerForQuestion_ShouldThrowException_WhenQuestionNotFound` | ✅ PASS | 0.003 |
| 14 | `getOfferById_ShouldThrowException_WhenOfferNotFound` | ✅ PASS | 0.002 |
| 15 | `getAllOffers_ShouldReturnListOfOfferDTOs` | ✅ PASS | 0.001 |
| 16 | `getServiceById_ShouldConvertRequestWithAllFields` | ✅ PASS | 0.001 |
| 17 | `deactivateRequest_WithUnauthorizedUser_ShouldThrowException` | ✅ PASS | 0.004 |
| 18 | `getServiceById_ShouldThrowResourceNotFoundException_WhenNeitherExists` | ✅ PASS | 0.002 |
| 19 | `createQuestionForService_ShouldThrowException_WhenUserNotFound` | ✅ PASS | 0.003 |
| 20 | `createAnswerForQuestion_ShouldThrowException_WhenQuestionAlreadyAnswered` | ✅ PASS | 0.002 |
| 21 | `getAllRequests_ShouldReturnListOfRequestDTOs` | ✅ PASS | 0.001 |
| 22 | `getRatingsForService_ShouldReturnEmptyForRequestWithNoRatings` | ✅ PASS | 0.008 |
| 23 | `getRatingsForService_ShouldReturnRatingsForRequest` | ✅ PASS | 0.006 |
| 24 | `createOffer_ShouldSuccessfullyCreateOfferWithTags` | ✅ PASS | 0.004 |
| 25 | `createRequest_ShouldSucceed_WhenBalanceIsExactlyEnough` | ✅ PASS | 0.001 |
| 26 | `deactivateOffer_WithNonExistentOffer_ShouldThrowException` | ✅ PASS | 0.003 |
| 27 | `createQuestionForService_ShouldThrowException_WhenContentIsNull` | ✅ PASS | 0.002 |
| 28 | `convertToAuthorDTO_ShouldUseDefaultBadgeWhenNoBadges` | ✅ PASS | 0.001 |
| 29 | `getRatingsForService_ShouldReturnRatingsForOffer` | ✅ PASS | 0.003 |
| 30 | `deactivateRequest_WithPendingHandshakes_ShouldThrowException` | ✅ PASS | 0.003 |
| 31 | `createRequest_ShouldThrowException_WhenUserNotFound` | ✅ PASS | 0.003 |
| 32 | `createAnswerForQuestion_ShouldThrowException_WhenContentIsWhitespace` | ✅ PASS | 0.003 |
| 33 | `getRequestById_ShouldReturnRequestDTO_WhenRequestExists` | ✅ PASS | 0.001 |
| 34 | `getActiveServices_ShouldReturnCombinedActiveOffersAndRequests` | ✅ PASS | 0.002 |
| 35 | `deactivateRequest_WithNoHandshakes_ShouldSucceed` | ✅ PASS | 0.001 |
| 36 | `getRequestsBySeeker_ShouldReturnRequests` | ✅ PASS | 0.002 |
| 37 | `createQuestionForService_ShouldThrowException_WhenContentIsEmpty` | ✅ PASS | 0.002 |
| 38 | `deactivateOffer_WithCompletedHandshakes_ShouldSucceed` | ✅ PASS | 0.001 |
| 39 | `createQuestionForService_ShouldThrowException_WhenServiceNotFound` | ✅ PASS | 0.002 |
| 40 | `deactivateOffer_WithUnauthorizedUser_ShouldThrowException` | ✅ PASS | 0.001 |
| 41 | `createAnswerForQuestion_ShouldThrowException_WhenUserNotFound` | ✅ PASS | 0.002 |
| 42 | `getActiveServices_ShouldExpireRequestsWithPastEndDate` | ✅ PASS | 0.001 |
| 43 | `getActiveOffers_ShouldReturnOnlyActiveOffers` | ✅ PASS | 0.002 |
| 44 | `createRequest_ShouldSuccessfullyCreateRequestWithTags` | ✅ PASS | 0.002 |
| 45 | `getServiceById_ShouldPrioritizeOffer_WhenBothOfferAndRequestExistWithSameId` | ✅ PASS | 0.002 |
| 46 | `formatLocation_ShouldHandleNullProvince` | ✅ PASS | 0.002 |
| 47 | `createOffer_ShouldThrowException_WhenUserNotFound` | ✅ PASS | 0.002 |
| 48 | `createOffer_ShouldWorkWithoutTags` | ✅ PASS | 0.002 |
| 49 | `getActiveServices_ShouldNotExpireServicesWithFutureEndDate` | ✅ PASS | 0.002 |
| 50 | `getQuestionsForService_ShouldReturnQuestionsForOffer` | ✅ PASS | 0.002 |
| 51 | `getServiceById_ShouldReturnRequestAsServiceDTO_WhenOnlyRequestExists` | ✅ PASS | 0.001 |
| 52 | `convertToAuthorDTO_ShouldUseEmailWhenNameIsNull` | ✅ PASS | 0.001 |
| 53 | `getUserServices_ShouldReturnEmptyList` | ✅ PASS | 0.001 |
| 54 | `convertToServiceDTO_ShouldHandleNullStatus` | ✅ PASS | 0.001 |
| 55 | `getAllServices_ShouldReturnCombinedOffersAndRequests` | ✅ PASS | 0.002 |
| 56 | `getQuestionsForService_ShouldThrowException_WhenServiceNotFound` | ✅ PASS | 0.001 |
| 57 | `getServiceById_ShouldReturnOfferAsServiceDTO_WhenOfferExists` | ✅ PASS | 0.001 |
| 58 | `getOffersByProvider_ShouldReturnOffers` | ✅ PASS | 0.001 |
| 59 | `getActiveServices_ShouldNotExpireServicesWithNullEndDate` | ✅ PASS | 0.001 |
| 60 | `deactivateOffer_WithNoHandshakes_ShouldSucceed` | ✅ PASS | 0.001 |
| 61 | `getActiveRequests_ShouldReturnOnlyActiveRequests` | ✅ PASS | 0.001 |
| 62 | `getQuestionsForService_ShouldReturnQuestionsForRequest` | ✅ PASS | 0.001 |
| 63 | `createRequest_ShouldThrowException_WhenInsufficientBalance` | ✅ PASS | 0.001 |
| 64 | `deactivateOffer_WithCancelledHandshakes_ShouldSucceed` | ✅ PASS | 0.001 |
| 65 | `createAnswerForQuestion_ShouldThrowException_WhenContentIsNull` | ✅ PASS | 0.002 |
| 66 | `deactivateOffer_WithConfirmedHandshakes_ShouldThrowException` | ✅ PASS | 0.002 |
| 67 | `convertOfferToServiceDTO_ShouldFormatLocation` | ✅ PASS | 0.002 |
| 68 | `getServiceById_ShouldConvertOfferWithAllFields` | ✅ PASS | 0.001 |
| 69 | `createOffer_ShouldCreateNewTagsWhenNotExist` | ✅ PASS | 0.001 |
| 70 | `formatLocation_ShouldReturnUnknownWhenBothNull` | ✅ PASS | 0.001 |
| 71 | `getRatingsForService_ShouldFilterOutRequestOwnerRatings` | ✅ PASS | 0.001 |
| 72 | `createRequest_ShouldWorkWithoutTags` | ✅ PASS | 0.001 |
| 73 | `createAnswerForQuestion_ShouldCreateAnswer` | ✅ PASS | 0.003 |
| 74 | `getActiveServices_ShouldExpireOffersWithPastEndDate` | ✅ PASS | 0.001 |
| 75 | `formatLocation_ShouldHandleNullDistrict` | ✅ PASS | 0.001 |
| 76 | `createQuestionForService_ShouldCreateQuestionForRequest` | ✅ PASS | 0.001 |
| 77 | `getUserServices_ShouldReturnCombinedOffersAndRequests` | ✅ PASS | 0.002 |
| 78 | `getAllServices_ShouldHandleMultipleOffersAndRequests` | ✅ PASS | 0.003 |

---

## 8. Recommendation Service - RecommendationServiceTest (12 tests)

**Package:** `com.thehive.service`  
**Execution Time:** 0.070 seconds  

| # | Test Name | Status | Time (s) |
|---|-----------|--------|----------|
| 1 | `getRecommendedServices_UserWithTransactionHistory_ReturnsPersonalizedRecommendations` | ✅ PASS | 0.044 |
| 2 | `findNearbyServices_UserWithoutGeohash_ReturnsRecentServices` | ✅ PASS | 0.001 |
| 3 | `getRecommendedServices_RespectsMaxResults` | ✅ PASS | 0.004 |
| 4 | `getRecommendedServices_UserWithNoHistory_ReturnsPopularServices` | ✅ PASS | 0.001 |
| 5 | `getRecommendedServices_ScoresBasedOnTagMatching` | ✅ PASS | 0.001 |
| 6 | `getRecommendedServices_FiltersServicesWithZeroScore` | ✅ PASS | 0.001 |
| 7 | `findNearbyServices_RespectsMaxResults` | ✅ PASS | 0.006 |
| 8 | `getRecommendedServices_FiltersUserOwnServices` | ✅ PASS | 0.002 |
| 9 | `getRecommendedServices_UserNotFound_ReturnsPopularServices` | ✅ PASS | 0.001 |
| 10 | `findNearbyServices_UserNotFound_ReturnsRecentServices` | ✅ PASS | 0.001 |
| 11 | `findNearbyServices_FiltersUserOwnServices` | ✅ PASS | 0.001 |
| 12 | `findNearbyServices_WithValidUserAndGeohash_ReturnsNearbyServices` | ✅ PASS | 0.001 |

---

## 9. Report Service - ReportServiceTest (26 tests)

**Package:** `com.thehive.service`  
**Execution Time:** 0.065 seconds  

| # | Test Name | Status | Time (s) |
|---|-----------|--------|----------|
| 1 | `createReport_WithRequestTypeAndRequestNotFound_ShouldThrowException` | ✅ PASS | 0.012 |
| 2 | `createReport_WithForumPostTypeAndMissingPostId_ShouldThrowException` | ✅ PASS | 0.002 |
| 3 | `getReportsByStatus_WithResolvedStatus_ShouldReturnResolvedReports` | ✅ PASS | 0.003 |
| 4 | `getReportsByStatus_WithNoReports_ShouldReturnEmptyList` | ✅ PASS | 0.001 |
| 5 | `createReport_WithUserType_ShouldSucceed` | ✅ PASS | 0.002 |
| 6 | `getReportById_WithExistingReport_ShouldReturnReport` | ✅ PASS | 0.002 |
| 7 | `createReport_WithForumPostType_ShouldSucceed` | ✅ PASS | 0.003 |
| 8 | `createReport_WithForumTopicTypeAndMissingTopicId_ShouldThrowException` | ✅ PASS | 0.002 |
| 9 | `getReportsByReporter_WithExistingReports_ShouldReturnReports` | ✅ PASS | 0.001 |
| 10 | `createReport_WithForumPostTypeAndPostNotFound_ShouldThrowException` | ✅ PASS | 0.002 |
| 11 | `createReport_WithOfferType_ShouldSucceed` | ✅ PASS | 0.002 |
| 12 | `getReportsByReporter_WithNoReports_ShouldReturnEmptyList` | ✅ PASS | 0.000 |
| 13 | `createReport_WithRequestTypeAndMissingRequestId_ShouldThrowException` | ✅ PASS | 0.002 |
| 14 | `getReportById_WithResolvedReport_ShouldReturnReportWithResolvedInfo` | ✅ PASS | 0.001 |
| 15 | `getReportById_WithNonExistentReport_ShouldThrowException` | ✅ PASS | 0.001 |
| 16 | `createReport_WithOfferTypeAndOfferNotFound_ShouldThrowException` | ✅ PASS | 0.002 |
| 17 | `createReport_WithReporterNotFound_ShouldThrowException` | ✅ PASS | 0.002 |
| 18 | `createReport_WithOfferTypeAndMissingOfferId_ShouldThrowException` | ✅ PASS | 0.002 |
| 19 | `getReportById_WithReportContainingAllContentTypes_ShouldReturnCompleteDTO` | ✅ PASS | 0.001 |
| 20 | `createReport_WithForumTopicType_ShouldSucceed` | ✅ PASS | 0.002 |
| 21 | `getAllReports_WithExistingReports_ShouldReturnAllReports` | ✅ PASS | 0.002 |
| 22 | `getAllReports_WithNoReports_ShouldReturnEmptyList` | ✅ PASS | 0.001 |
| 23 | `getReportsByStatus_WithOpenStatus_ShouldReturnOpenReports` | ✅ PASS | 0.001 |
| 24 | `createReport_WithReportedUserNotFound_ShouldThrowException` | ✅ PASS | 0.002 |
| 25 | `createReport_WithForumTopicTypeAndTopicNotFound_ShouldThrowException` | ✅ PASS | 0.001 |
| 26 | `createReport_WithRequestType_ShouldSucceed` | ✅ PASS | 0.002 |

---

## 10. Timebank Transaction Service - TimebankTransactionServiceTest (5 tests)

**Package:** `com.thehive.service`  
**Execution Time:** 0.013 seconds  

| # | Test Name | Status | Time (s) |
|---|-----------|--------|----------|
| 1 | `createTransaction_Success` | ✅ PASS | 0.003 |
| 2 | `createTransaction_HandshakeNotFound_ThrowsException` | ✅ PASS | 0.003 |
| 3 | `createTransaction_InsufficientBalance_ThrowsException` | ✅ PASS | 0.002 |
| 4 | `createTransaction_ReceiverNotFound_ThrowsException` | ✅ PASS | 0.001 |
| 5 | `createTransaction_SenderNotFound_ThrowsException` | ✅ PASS | 0.001 |

---

## Test Coverage Analysis

### Service Layer Coverage
- **Authentication & Authorization**: Complete coverage of JWT utilities, login, registration, and profile management
- **User Management**: Admin operations, user actions, and statistics tracking
- **Marketplace**: Full coverage of offers, requests, questions/answers, and deactivation flows
- **Handshake System**: Comprehensive testing of handshake lifecycle, confirmations, and cancellations
- **Rating System**: User ratings, role assignments, and completion status changes
- **Badge System**: Progressive badge awards based on completed handshakes
- **Forum**: Topic and post management with authorization checks
- **Reporting**: Multi-type content reporting with validation
- **Recommendations**: Personalized and location-based service recommendations
- **Transactions**: Timebank balance management and transaction creation

---

## Conclusion

All 282 unit tests passed successfully with 100% success rate, demonstrating test coverage across all service layers.

The complete test results are documented in this page and also available as the raw HTML Surefire report (surefire-report.html, CSS removed for size). Both contain the same data: all 282 unit tests covering authentication, marketplace, handshakes, badges, and other services. Download the HTML version to view it in your browser with the original Maven Surefire format.

[surefire-report.html](https://github.com/user-attachments/files/24271698/surefire-report.html)



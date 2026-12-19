# End-to-End Reference Pattern

`UserFailure` below is the user feature's sealed failure base; its concrete `final` variants (`UserValidationFailure`, `UserTimeoutFailure`, `UserNetworkFailure`, `UserDataParseFailure`, `UserUnknownFailure`) live in `features/user/domain/failures/user_failure.dart`. There are no concrete failure classes in `core/error/`.

```dart
// domain/repositories/user_repository.dart
abstract interface class UserRepository {
  Future<Result<User, UserFailure>> fetchUser(String userId);
}

// application/usecases/get_user_profile_usecase.dart
class GetUserProfileUseCase {
  GetUserProfileUseCase(this._repository);
  final UserRepository _repository;

  Future<Result<User, UserFailure>> call(String userId) async {
    if (userId.trim().isEmpty) {
      return const Result.error(
        UserValidationFailure(message: 'User ID cannot be empty'),
      );
    }
    return _repository.fetchUser(userId);
  }
}

// data/repositories/user_repository_impl.dart
class UserRepositoryImpl implements UserRepository {
  UserRepositoryImpl(this._remote, this._local, this._mapper);
  final UserRemoteDataSource _remote;
  final UserLocalDataSource _local;
  final UserMapper _mapper;

  @override
  Future<Result<User, UserFailure>> fetchUser(String userId) async {
    try {
      final dto = await _remote.getUser(userId);
      // Map and validate before caching so malformed DTOs are not persisted.
      final entity = _mapper.toEntity(dto);
      await _local.cacheUser(dto);
      return Result.success(entity);
    } on UserFailure catch (error) {
      return Result.error(error);
    } on TimeoutException catch (e, st) {
      return Result.error(
        UserTimeoutFailure(message: 'Request timed out', cause: e, stackTrace: st),
      );
    } on NetworkException catch (e, st) {
      return Result.error(
        UserNetworkFailure(message: e.message, cause: e, stackTrace: st),
      );
    } on FormatException catch (e, st) {
      // Catches FormatException raised by DataSource / DTO.fromJson.
      return Result.error(
        UserDataParseFailure(message: 'Invalid response format', cause: e, stackTrace: st),
      );
    } on Exception catch (e, st) {
      return Result.error(
        UserUnknownFailure(message: 'Unexpected error', cause: e, stackTrace: st),
      );
    }
  }
}

// ui/state/user_profile_state.dart
final class UserProfileState {
  const UserProfileState({
    required this.isLoading,
    this.user,
    this.errorMessage,
  });

  const UserProfileState.initial()
      : isLoading = false,
        user = null,
        errorMessage = null;

  final bool isLoading;
  final User? user;
  final String? errorMessage;

  // Use nullable-returning closures for clearable nullable fields so omitted
  // arguments stay distinct from explicitly passing () => null.
  UserProfileState copyWith({
    bool? isLoading,
    User? Function()? user,
    String? Function()? errorMessage,
  }) {
    return UserProfileState(
      isLoading: isLoading ?? this.isLoading,
      user: user != null ? user() : this.user,
      errorMessage: errorMessage != null ? errorMessage() : this.errorMessage,
    );
  }
}

// ui/viewmodels/user_profile_viewmodel.dart
// Note: If using Riverpod/Cubit, lifecycle cancellation is managed automatically.
class UserProfileViewModel extends ChangeNotifier {
  UserProfileViewModel(this._getUserProfile);
  final GetUserProfileUseCase _getUserProfile;

  UserProfileState _state = const UserProfileState.initial();
  UserProfileState get state => _state;

  bool _disposed = false;

  Future<void> loadProfile(String userId) async {
    _state = _state.copyWith(isLoading: true, errorMessage: () => null);
    _safeNotifyListeners();

    final result = await _getUserProfile(userId);
    if (_disposed) return;

    _state = switch (result) {
      Success(:final value) => _state.copyWith(
          isLoading: false,
          user: () => value,
          errorMessage: () => null,
        ),
      Err(:final error) => _state.copyWith(
          isLoading: false,
          errorMessage: () => _mapFailureToMessage(error),
        ),
    };
    _safeNotifyListeners();
  }

  String _mapFailureToMessage(UserFailure failure) => switch (failure) {
        UserValidationFailure() => 'Please enter a valid user ID.',
        UserTimeoutFailure() => 'The request timed out. Please try again.',
        UserNetworkFailure() => 'Network error. Check your connection.',
        UserDataParseFailure() => 'Unable to read user data.',
        UserUnknownFailure() => 'Something went wrong. Please try again.',
      };

  void _safeNotifyListeners() {
    if (!_disposed) notifyListeners();
  }

  @override
  void dispose() {
    _disposed = true;
    super.dispose();
  }
}
```

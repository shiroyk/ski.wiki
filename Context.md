Every extracting task has a unique **context**.
**Context** contains methods such as timeout control and temporary variable access.
# Cancel
Cancel this context releases resources associated with it.
# Deadline
Deadline returns the time when work done on behalf of this context should be canceled.
# Done
Done returns a channel that's closed when work done on behalf of this context should be canceled.
# Value
Value returns the value associated with this context for key, or nil.
# GetValue
GetValue same as Value.
# SetValue
SetValue value associated with key.
# ClearValue
ClearValue clean all values.
# Logger
Logger returns the logger.
# BaseURL
BaseURL returns the base URL string.
# RedirectURL
RedirectURL returns the redirect URL string
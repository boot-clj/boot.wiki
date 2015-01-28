In order for Emacs to recognise .boot files as valid Clojure source code, include the following in your .init file. 

```emacs
(add-to-list 'auto-mode-alist '("\\.boot\\'" . clojure-mode))
```

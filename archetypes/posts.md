{{- $slug := replaceRE "^\\d{4}-\\d{2}-\\d{2}-" "" .Name -}}
---
title: "{{ replace $slug "-" " " | title }}"
date: {{ now.Format "2006-01-02" }}
slug: "{{ $slug }}"
draft: true
tags: []
---
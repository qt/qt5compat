# Copyright (C) 2022 The Qt Company Ltd.
# SPDX-License-Identifier: BSD-3-Clause

# Generated from qtextcodec.pro.

#####################################################################
## tst_bench_qtextcodec Binary:
#####################################################################

qt_internal_add_benchmark(tst_bench_qtextcodec
    SOURCES
        main.cpp
    TESTDATA
        utf-8.txt
    LIBRARIES
        Qt::Core5Compat
        Qt::Test
)

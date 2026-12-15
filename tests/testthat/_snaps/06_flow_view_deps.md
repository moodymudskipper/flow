# flow_view_deps works

    Code
      flow_view_deps(here::i_am, out = "data")
    Output
                          child_header             external_ref child_style
      1                      i_am (14)      rprojroot::has_file      expfun
      2                    dr_here (1)                     NULL      expfun
      3             format_dr_here (5)                     NULL    unexpfun
      4              format_reason (9) rprojroot::get_root_desc    unexpfun
      5 format_root_criteria_items (4)                     NULL    unexpfun
      6                       here (1)                     NULL      expfun
      7             mockable_getwd (6)                     NULL    unexpfun
      8                set_fix_fun (5)                     NULL    unexpfun
      9              set_root_crit (1)                     NULL    unexpfun
             parent_header parent_style
      1                 NA           NA
      2          i_am (14)       expfun
      3        dr_here (1)       expfun
      4 format_dr_here (5)     unexpfun
      5  format_reason (9)     unexpfun
      6 format_dr_here (5)     unexpfun
      7          i_am (14)       expfun
      8          i_am (14)       expfun
      9          i_am (14)       expfun
                                                                                              code
      1                                                   [<expfun> i_am (14)|rprojroot::has_file]
      2                                             [<expfun> i_am (14)] -> [<expfun> dr_here (1)]
      3                                  [<expfun> dr_here (1)] -> [<unexpfun> format_dr_here (5)]
      4 [<unexpfun> format_dr_here (5)] -> [<unexpfun> format_reason (9)|rprojroot::get_root_desc]
      5              [<unexpfun> format_reason (9)] -> [<unexpfun> format_root_criteria_items (4)]
      6                                     [<unexpfun> format_dr_here (5)] -> [<expfun> here (1)]
      7                                    [<expfun> i_am (14)] -> [<unexpfun> mockable_getwd (6)]
      8                                       [<expfun> i_am (14)] -> [<unexpfun> set_fix_fun (5)]
      9                                     [<expfun> i_am (14)] -> [<unexpfun> set_root_crit (1)]
    Code
      flow_view_deps(list(`here::i_am` = here::i_am), out = "data")
    Output
                          child_header             external_ref child_style
      1                      i_am (14)      rprojroot::has_file      expfun
      2                    dr_here (1)                     NULL      expfun
      3             format_dr_here (5)                     NULL    unexpfun
      4              format_reason (9) rprojroot::get_root_desc    unexpfun
      5 format_root_criteria_items (4)                     NULL    unexpfun
      6                       here (1)                     NULL      expfun
      7             mockable_getwd (6)                     NULL    unexpfun
      8                set_fix_fun (5)                     NULL    unexpfun
      9              set_root_crit (1)                     NULL    unexpfun
             parent_header parent_style
      1                 NA           NA
      2          i_am (14)       expfun
      3        dr_here (1)       expfun
      4 format_dr_here (5)     unexpfun
      5  format_reason (9)     unexpfun
      6 format_dr_here (5)     unexpfun
      7          i_am (14)       expfun
      8          i_am (14)       expfun
      9          i_am (14)       expfun
                                                                                              code
      1                                                   [<expfun> i_am (14)|rprojroot::has_file]
      2                                             [<expfun> i_am (14)] -> [<expfun> dr_here (1)]
      3                                  [<expfun> dr_here (1)] -> [<unexpfun> format_dr_here (5)]
      4 [<unexpfun> format_dr_here (5)] -> [<unexpfun> format_reason (9)|rprojroot::get_root_desc]
      5              [<unexpfun> format_reason (9)] -> [<unexpfun> format_root_criteria_items (4)]
      6                                     [<unexpfun> format_dr_here (5)] -> [<expfun> here (1)]
      7                                    [<expfun> i_am (14)] -> [<unexpfun> mockable_getwd (6)]
      8                                       [<expfun> i_am (14)] -> [<unexpfun> set_fix_fun (5)]
      9                                     [<expfun> i_am (14)] -> [<unexpfun> set_root_crit (1)]
    Code
      flow_view_deps(here::i_am, max_depth = 3, out = "data")
    Output
              child_header        external_ref child_style parent_header parent_style
      1          i_am (14) rprojroot::has_file      expfun            NA           NA
      2        dr_here (1)                NULL      expfun     i_am (14)       expfun
      3 format_dr_here (5)                NULL     trimmed   dr_here (1)       expfun
      4 mockable_getwd (6)                NULL    unexpfun     i_am (14)       expfun
      5    set_fix_fun (5)                NULL    unexpfun     i_am (14)       expfun
      6  set_root_crit (1)                NULL    unexpfun     i_am (14)       expfun
                                                            code
      1                 [<expfun> i_am (14)|rprojroot::has_file]
      2           [<expfun> i_am (14)] -> [<expfun> dr_here (1)]
      3 [<expfun> dr_here (1)] -> [<trimmed> format_dr_here (5)]
      4  [<expfun> i_am (14)] -> [<unexpfun> mockable_getwd (6)]
      5     [<expfun> i_am (14)] -> [<unexpfun> set_fix_fun (5)]
      6   [<expfun> i_am (14)] -> [<unexpfun> set_root_crit (1)]
    Code
      flow_view_deps(here::i_am, trim = "format_reason", out = "data")
    Output
              child_header             external_ref child_style      parent_header
      1          i_am (14)      rprojroot::has_file      expfun                 NA
      2        dr_here (1)                     NULL      expfun          i_am (14)
      3 format_dr_here (5)                     NULL    unexpfun        dr_here (1)
      4  format_reason (9) rprojroot::get_root_desc     trimmed format_dr_here (5)
      5           here (1)                     NULL      expfun format_dr_here (5)
      6 mockable_getwd (6)                     NULL    unexpfun          i_am (14)
      7    set_fix_fun (5)                     NULL    unexpfun          i_am (14)
      8  set_root_crit (1)                     NULL    unexpfun          i_am (14)
        parent_style
      1           NA
      2       expfun
      3       expfun
      4     unexpfun
      5     unexpfun
      6       expfun
      7       expfun
      8       expfun
                                                                                             code
      1                                                  [<expfun> i_am (14)|rprojroot::has_file]
      2                                            [<expfun> i_am (14)] -> [<expfun> dr_here (1)]
      3                                 [<expfun> dr_here (1)] -> [<unexpfun> format_dr_here (5)]
      4 [<unexpfun> format_dr_here (5)] -> [<trimmed> format_reason (9)|rprojroot::get_root_desc]
      5                                    [<unexpfun> format_dr_here (5)] -> [<expfun> here (1)]
      6                                   [<expfun> i_am (14)] -> [<unexpfun> mockable_getwd (6)]
      7                                      [<expfun> i_am (14)] -> [<unexpfun> set_fix_fun (5)]
      8                                    [<expfun> i_am (14)] -> [<unexpfun> set_root_crit (1)]
    Code
      flow_view_deps(here::i_am, promote = "rprojroot::has_file", out = "data")
    Output
                           child_header
      1                       i_am (14)
      2                     dr_here (1)
      3              format_dr_here (5)
      4               format_reason (9)
      5  format_root_criteria_items (4)
      6                        here (1)
      7              mockable_getwd (6)
      8                 set_fix_fun (5)
      9               set_root_crit (1)
      10       rprojroot::has_file (26)
                                                                                                                          external_ref
      1                                                                                                                           NULL
      2                                                                                                                           NULL
      3                                                                                                                           NULL
      4                                                                                                       rprojroot::get_root_desc
      5                                                                                                                           NULL
      6                                                                                                                           NULL
      7                                                                                                                           NULL
      8                                                                                                                           NULL
      9                                                                                                                           NULL
      10 rprojroot:::check_relative, rprojroot:::format_lines, rprojroot:::match_contents, rprojroot:::path, rprojroot::root_criterion
         child_style      parent_header parent_style
      1       expfun                 NA           NA
      2       expfun          i_am (14)       expfun
      3     unexpfun        dr_here (1)       expfun
      4     unexpfun format_dr_here (5)     unexpfun
      5     unexpfun  format_reason (9)     unexpfun
      6       expfun format_dr_here (5)     unexpfun
      7     unexpfun          i_am (14)       expfun
      8     unexpfun          i_am (14)       expfun
      9     unexpfun          i_am (14)       expfun
      10      expfun          i_am (14)       expfun
                                                                                                                                                                                          code
      1                                                                                                                                                                   [<expfun> i_am (14)]
      2                                                                                                                                         [<expfun> i_am (14)] -> [<expfun> dr_here (1)]
      3                                                                                                                              [<expfun> dr_here (1)] -> [<unexpfun> format_dr_here (5)]
      4                                                                                             [<unexpfun> format_dr_here (5)] -> [<unexpfun> format_reason (9)|rprojroot::get_root_desc]
      5                                                                                                          [<unexpfun> format_reason (9)] -> [<unexpfun> format_root_criteria_items (4)]
      6                                                                                                                                 [<unexpfun> format_dr_here (5)] -> [<expfun> here (1)]
      7                                                                                                                                [<expfun> i_am (14)] -> [<unexpfun> mockable_getwd (6)]
      8                                                                                                                                   [<expfun> i_am (14)] -> [<unexpfun> set_fix_fun (5)]
      9                                                                                                                                 [<expfun> i_am (14)] -> [<unexpfun> set_root_crit (1)]
      10 [<expfun> i_am (14)] -> [<expfun> rprojroot::has_file (26)|rprojroot:::check_relative|rprojroot:::format_lines|rprojroot:::match_contents|rprojroot:::path|rprojroot::root_criterion]
    Code
      flow_view_deps(here::i_am, demote = "format_reason", out = "data")
    Output
              child_header         external_ref child_style      parent_header
      1          i_am (14)  rprojroot::has_file      expfun                 NA
      2        dr_here (1)                 NULL      expfun          i_am (14)
      3 format_dr_here (5) here:::format_reason    unexpfun        dr_here (1)
      4           here (1)                 NULL      expfun format_dr_here (5)
      5 mockable_getwd (6)                 NULL    unexpfun          i_am (14)
      6    set_fix_fun (5)                 NULL    unexpfun          i_am (14)
      7  set_root_crit (1)                 NULL    unexpfun          i_am (14)
        parent_style
      1           NA
      2       expfun
      3       expfun
      4     unexpfun
      5       expfun
      6       expfun
      7       expfun
                                                                                  code
      1                                       [<expfun> i_am (14)|rprojroot::has_file]
      2                                 [<expfun> i_am (14)] -> [<expfun> dr_here (1)]
      3 [<expfun> dr_here (1)] -> [<unexpfun> format_dr_here (5)|here:::format_reason]
      4                         [<unexpfun> format_dr_here (5)] -> [<expfun> here (1)]
      5                        [<expfun> i_am (14)] -> [<unexpfun> mockable_getwd (6)]
      6                           [<expfun> i_am (14)] -> [<unexpfun> set_fix_fun (5)]
      7                         [<expfun> i_am (14)] -> [<unexpfun> set_root_crit (1)]
    Code
      flow_view_deps(here::i_am, hide = "format_dr_here", out = "data")
    Output
              child_header        external_ref child_style parent_header parent_style
      1          i_am (14) rprojroot::has_file      expfun            NA           NA
      2        dr_here (1)                NULL      expfun     i_am (14)       expfun
      3 mockable_getwd (6)                NULL    unexpfun     i_am (14)       expfun
      4    set_fix_fun (5)                NULL    unexpfun     i_am (14)       expfun
      5  set_root_crit (1)                NULL    unexpfun     i_am (14)       expfun
                                                           code
      1                [<expfun> i_am (14)|rprojroot::has_file]
      2          [<expfun> i_am (14)] -> [<expfun> dr_here (1)]
      3 [<expfun> i_am (14)] -> [<unexpfun> mockable_getwd (6)]
      4    [<expfun> i_am (14)] -> [<unexpfun> set_fix_fun (5)]
      5  [<expfun> i_am (14)] -> [<unexpfun> set_root_crit (1)]
    Code
      flow_view_deps(here::i_am, show_imports = "packages", out = "data")
    Output
                          child_header external_ref child_style      parent_header
      1                      i_am (14)  {rprojroot}      expfun                 NA
      2                    dr_here (1)         NULL      expfun          i_am (14)
      3             format_dr_here (5)         NULL    unexpfun        dr_here (1)
      4              format_reason (9)  {rprojroot}    unexpfun format_dr_here (5)
      5 format_root_criteria_items (4)         NULL    unexpfun  format_reason (9)
      6                       here (1)         NULL      expfun format_dr_here (5)
      7             mockable_getwd (6)         NULL    unexpfun          i_am (14)
      8                set_fix_fun (5)         NULL    unexpfun          i_am (14)
      9              set_root_crit (1)         NULL    unexpfun          i_am (14)
        parent_style
      1           NA
      2       expfun
      3       expfun
      4     unexpfun
      5     unexpfun
      6     unexpfun
      7       expfun
      8       expfun
      9       expfun
                                                                                 code
      1                                              [<expfun> i_am (14)|{rprojroot}]
      2                                [<expfun> i_am (14)] -> [<expfun> dr_here (1)]
      3                     [<expfun> dr_here (1)] -> [<unexpfun> format_dr_here (5)]
      4 [<unexpfun> format_dr_here (5)] -> [<unexpfun> format_reason (9)|{rprojroot}]
      5 [<unexpfun> format_reason (9)] -> [<unexpfun> format_root_criteria_items (4)]
      6                        [<unexpfun> format_dr_here (5)] -> [<expfun> here (1)]
      7                       [<expfun> i_am (14)] -> [<unexpfun> mockable_getwd (6)]
      8                          [<expfun> i_am (14)] -> [<unexpfun> set_fix_fun (5)]
      9                        [<expfun> i_am (14)] -> [<unexpfun> set_root_crit (1)]
    Code
      flow_view_deps(here::i_am, show_imports = "none", out = "data")
    Output
                          child_header external_ref child_style      parent_header
      1                      i_am (14)         NULL      expfun                 NA
      2                    dr_here (1)         NULL      expfun          i_am (14)
      3             format_dr_here (5)         NULL    unexpfun        dr_here (1)
      4              format_reason (9)         NULL    unexpfun format_dr_here (5)
      5 format_root_criteria_items (4)         NULL    unexpfun  format_reason (9)
      6                       here (1)         NULL      expfun format_dr_here (5)
      7             mockable_getwd (6)         NULL    unexpfun          i_am (14)
      8                set_fix_fun (5)         NULL    unexpfun          i_am (14)
      9              set_root_crit (1)         NULL    unexpfun          i_am (14)
        parent_style
      1           NA
      2       expfun
      3       expfun
      4     unexpfun
      5     unexpfun
      6     unexpfun
      7       expfun
      8       expfun
      9       expfun
                                                                                 code
      1                                                          [<expfun> i_am (14)]
      2                                [<expfun> i_am (14)] -> [<expfun> dr_here (1)]
      3                     [<expfun> dr_here (1)] -> [<unexpfun> format_dr_here (5)]
      4             [<unexpfun> format_dr_here (5)] -> [<unexpfun> format_reason (9)]
      5 [<unexpfun> format_reason (9)] -> [<unexpfun> format_root_criteria_items (4)]
      6                        [<unexpfun> format_dr_here (5)] -> [<expfun> here (1)]
      7                       [<expfun> i_am (14)] -> [<unexpfun> mockable_getwd (6)]
      8                          [<expfun> i_am (14)] -> [<unexpfun> set_fix_fun (5)]
      9                        [<expfun> i_am (14)] -> [<unexpfun> set_root_crit (1)]
    Code
      flow_view_deps(here::i_am, lines = FALSE, out = "data")
    Output
                      child_header             external_ref child_style
      1                       i_am      rprojroot::has_file      expfun
      2                    dr_here                     NULL      expfun
      3             format_dr_here                     NULL    unexpfun
      4              format_reason rprojroot::get_root_desc    unexpfun
      5 format_root_criteria_items                     NULL    unexpfun
      6                       here                     NULL      expfun
      7             mockable_getwd                     NULL    unexpfun
      8                set_fix_fun                     NULL    unexpfun
      9              set_root_crit                     NULL    unexpfun
         parent_header parent_style
      1             NA           NA
      2           i_am       expfun
      3        dr_here       expfun
      4 format_dr_here     unexpfun
      5  format_reason     unexpfun
      6 format_dr_here     unexpfun
      7           i_am       expfun
      8           i_am       expfun
      9           i_am       expfun
                                                                                      code
      1                                                [<expfun> i_am|rprojroot::has_file]
      2                                              [<expfun> i_am] -> [<expfun> dr_here]
      3                                  [<expfun> dr_here] -> [<unexpfun> format_dr_here]
      4 [<unexpfun> format_dr_here] -> [<unexpfun> format_reason|rprojroot::get_root_desc]
      5              [<unexpfun> format_reason] -> [<unexpfun> format_root_criteria_items]
      6                                     [<unexpfun> format_dr_here] -> [<expfun> here]
      7                                     [<expfun> i_am] -> [<unexpfun> mockable_getwd]
      8                                        [<expfun> i_am] -> [<unexpfun> set_fix_fun]
      9                                      [<expfun> i_am] -> [<unexpfun> set_root_crit]
    Code
      flow_view_deps(here::i_am, promote = c(pattern = "rprojroot::.*"), out = "data")
    Output
                                child_header external_ref child_style
      1                            i_am (14)         NULL      expfun
      2                          dr_here (1)         NULL      expfun
      3                   format_dr_here (5)         NULL    unexpfun
      4                    format_reason (9)         NULL    unexpfun
      5       format_root_criteria_items (4)         NULL    unexpfun
      6         rprojroot::get_root_desc (7)         NULL      expfun
      7                             here (1)         NULL      expfun
      8                   mockable_getwd (6)         NULL    unexpfun
      9                      set_fix_fun (5)         NULL    unexpfun
      10                   set_root_crit (1)         NULL    unexpfun
      11            rprojroot::has_file (26)         NULL      expfun
      12      rprojroot:::check_relative (4)         NULL    unexpfun
      13    rprojroot:::is_absolute_path (1)         NULL    unexpfun
      14        rprojroot:::format_lines (3)         NULL    unexpfun
      15      rprojroot:::match_contents (5)         NULL    unexpfun
      16               rprojroot:::path (15)         NULL    unexpfun
      17      rprojroot::root_criterion (13)         NULL      expfun
      18      rprojroot:::check_testfun (10)         NULL    unexpfun
      19 rprojroot:::make_find_root_file (4)         NULL    unexpfun
      20      rprojroot::find_root_file (12)         NULL      expfun
      21           rprojroot::find_root (17)         NULL      expfun
      22    rprojroot::as_root_criterion (1)         NULL      expfun
      23     rprojroot:::get_start_path (14)         NULL    unexpfun
      24     rprojroot:::stop_start_path (2)         NULL    unexpfun
      25           rprojroot:::user_call (8)         NULL    unexpfun
      26          rprojroot:::is_fs_root (2)         NULL    unexpfun
      27    rprojroot:::is_absolute_path (1)         NULL    unexpfun
      28               rprojroot:::path (15)         NULL    unexpfun
      29 rprojroot:::make_fix_root_file (17)         NULL    unexpfun
      30           rprojroot::find_root (17)         NULL      expfun
      31    rprojroot:::is_absolute_path (1)         NULL    unexpfun
      32               rprojroot:::path (15)         NULL    unexpfun
                               parent_header parent_style
      1                                   NA           NA
      2                            i_am (14)       expfun
      3                          dr_here (1)       expfun
      4                   format_dr_here (5)     unexpfun
      5                    format_reason (9)     unexpfun
      6                    format_reason (9)     unexpfun
      7                   format_dr_here (5)     unexpfun
      8                            i_am (14)       expfun
      9                            i_am (14)       expfun
      10                           i_am (14)       expfun
      11                           i_am (14)       expfun
      12            rprojroot::has_file (26)       expfun
      13      rprojroot:::check_relative (4)     unexpfun
      14            rprojroot::has_file (26)       expfun
      15            rprojroot::has_file (26)       expfun
      16            rprojroot::has_file (26)       expfun
      17            rprojroot::has_file (26)       expfun
      18      rprojroot::root_criterion (13)       expfun
      19      rprojroot::root_criterion (13)       expfun
      20 rprojroot:::make_find_root_file (4)     unexpfun
      21      rprojroot::find_root_file (12)       expfun
      22           rprojroot::find_root (17)       expfun
      23           rprojroot::find_root (17)       expfun
      24     rprojroot:::get_start_path (14)     unexpfun
      25     rprojroot:::stop_start_path (2)     unexpfun
      26           rprojroot::find_root (17)       expfun
      27      rprojroot::find_root_file (12)       expfun
      28 rprojroot:::make_find_root_file (4)     unexpfun
      29      rprojroot::root_criterion (13)       expfun
      30 rprojroot:::make_fix_root_file (17)     unexpfun
      31 rprojroot:::make_fix_root_file (17)     unexpfun
      32      rprojroot::root_criterion (13)       expfun
                                                                                                      code
      1                                                                               [<expfun> i_am (14)]
      2                                                     [<expfun> i_am (14)] -> [<expfun> dr_here (1)]
      3                                          [<expfun> dr_here (1)] -> [<unexpfun> format_dr_here (5)]
      4                                  [<unexpfun> format_dr_here (5)] -> [<unexpfun> format_reason (9)]
      5                      [<unexpfun> format_reason (9)] -> [<unexpfun> format_root_criteria_items (4)]
      6                          [<unexpfun> format_reason (9)] -> [<expfun> rprojroot::get_root_desc (7)]
      7                                             [<unexpfun> format_dr_here (5)] -> [<expfun> here (1)]
      8                                            [<expfun> i_am (14)] -> [<unexpfun> mockable_getwd (6)]
      9                                               [<expfun> i_am (14)] -> [<unexpfun> set_fix_fun (5)]
      10                                            [<expfun> i_am (14)] -> [<unexpfun> set_root_crit (1)]
      11                                       [<expfun> i_am (14)] -> [<expfun> rprojroot::has_file (26)]
      12                [<expfun> rprojroot::has_file (26)] -> [<unexpfun> rprojroot:::check_relative (4)]
      13      [<unexpfun> rprojroot:::check_relative (4)] -> [<unexpfun> rprojroot:::is_absolute_path (1)]
      14                  [<expfun> rprojroot::has_file (26)] -> [<unexpfun> rprojroot:::format_lines (3)]
      15                [<expfun> rprojroot::has_file (26)] -> [<unexpfun> rprojroot:::match_contents (5)]
      16                         [<expfun> rprojroot::has_file (26)] -> [<unexpfun> rprojroot:::path (15)]
      17                  [<expfun> rprojroot::has_file (26)] -> [<expfun> rprojroot::root_criterion (13)]
      18          [<expfun> rprojroot::root_criterion (13)] -> [<unexpfun> rprojroot:::check_testfun (10)]
      19     [<expfun> rprojroot::root_criterion (13)] -> [<unexpfun> rprojroot:::make_find_root_file (4)]
      20     [<unexpfun> rprojroot:::make_find_root_file (4)] -> [<expfun> rprojroot::find_root_file (12)]
      21                 [<expfun> rprojroot::find_root_file (12)] -> [<expfun> rprojroot::find_root (17)]
      22               [<expfun> rprojroot::find_root (17)] -> [<expfun> rprojroot::as_root_criterion (1)]
      23              [<expfun> rprojroot::find_root (17)] -> [<unexpfun> rprojroot:::get_start_path (14)]
      24      [<unexpfun> rprojroot:::get_start_path (14)] -> [<unexpfun> rprojroot:::stop_start_path (2)]
      25            [<unexpfun> rprojroot:::stop_start_path (2)] -> [<unexpfun> rprojroot:::user_call (8)]
      26                   [<expfun> rprojroot::find_root (17)] -> [<unexpfun> rprojroot:::is_fs_root (2)]
      27        [<expfun> rprojroot::find_root_file (12)] -> [<unexpfun> rprojroot:::is_absolute_path (1)]
      28            [<unexpfun> rprojroot:::make_find_root_file (4)] -> [<unexpfun> rprojroot:::path (15)]
      29     [<expfun> rprojroot::root_criterion (13)] -> [<unexpfun> rprojroot:::make_fix_root_file (17)]
      30          [<unexpfun> rprojroot:::make_fix_root_file (17)] -> [<expfun> rprojroot::find_root (17)]
      31 [<unexpfun> rprojroot:::make_fix_root_file (17)] -> [<unexpfun> rprojroot:::is_absolute_path (1)]
      32                   [<expfun> rprojroot::root_criterion (13)] -> [<unexpfun> rprojroot:::path (15)]
    Code
      flow_view_deps(`%in%`, out = "data")
    Output
        child_header external_ref child_style parent_header parent_style
      1     %in% (1)         NULL      expfun            NA           NA
                       code
      1 [<expfun> %in% (1)]
    Code
      flow_view_deps(`%in%`, out = "data")
    Output
        child_header external_ref child_style parent_header parent_style
      1     %in% (1)         NULL      expfun            NA           NA
                       code
      1 [<expfun> %in% (1)]

# flow_view_deps include_formals works

    Code
      flow_view_deps(fun_with_formals, include_formals = FALSE, out = "data")
    Output
                child_header external_ref child_style parent_header parent_style
      1 fun_with_formals (1)         NULL      expfun            NA           NA
                                   code
      1 [<expfun> fun_with_formals (1)]
    Code
      flow_view_deps(fun_with_formals, include_formals = TRUE, out = "data")
    Output
                child_header external_ref child_style parent_header parent_style
      1 fun_with_formals (1)  utils::head      expfun            NA           NA
                                               code
      1 [<expfun> fun_with_formals (1)|utils::head]

# flow_view_deps works on functions defined in a local env

    Code
      flow_view_deps(caller, out = "data")
    Output
        child_header external_ref child_style parent_header parent_style
      1   caller (1)  utils::head      expfun            NA           NA
      2   callee (1)         NULL      expfun    caller (1)       expfun
                                                  code
      1              [<expfun> caller (1)|utils::head]
      2 [<expfun> caller (1)] -> [<expfun> callee (1)]
    Code
      flow_view_deps(list(caller = caller), out = "data")
    Output
        child_header external_ref child_style parent_header parent_style
      1   caller (1)  utils::head      expfun            NA           NA
      2   callee (1)         NULL      expfun    caller (1)       expfun
                                                  code
      1              [<expfun> caller (1)|utils::head]
      2 [<expfun> caller (1)] -> [<expfun> callee (1)]


.. file-id: 6831
.. generated: 2025-11-06T03:45:02.200147Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. note::

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.

.. separator: 9

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_96.png
    :align: left
    :width: 50%

    Demo figure.

.. separator: 3

.. code-block:: yaml

    key: value
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 240px
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_92.png
    :align: right
    :width: 480px

    Performance case.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_13.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. figure:: /images/fig_99.png
    :align: center
    :width: 75%

    Performance case.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_1.png
    :alt: diagram
    :align: left
    :width: 480px
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. code-block:: json

    { "k": "v" }
.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 480px
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 6

.. figure:: /images/fig_97.png
    :align: left
    :width: 480px

    Test only.
.. figure:: /images/fig_42.png
    :align: left
    :width: 480px

    Performance case.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 5

.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 5

.. code-block:: bash

    echo hello
.. image:: /images/example_1.png
    :alt: example
    :align: center
    :width: 480px

.. separator: 7

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_43.png
    :align: right
    :width: 75%

    Caption with *emphasis*.

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

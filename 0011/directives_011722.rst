.. file-id: 11722
.. generated: 2025-11-06T03:45:03.097583Z

Directive Stress Suite
======================

.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 120px
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 120px
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 3

.. figure:: /images/fig_93.png
    :align: center
    :width: 50%

    Performance case.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: yaml

    key: value
.. figure:: /images/fig_64.png
    :align: left
    :width: 480px

    Sample caption.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 7

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: yaml

    key: value
.. admonition:: Warning

    Curabitur sodales ligula in libero.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_39.png
    :align: left
    :width: 50%

    Caption with *emphasis*.
.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. figure:: /images/fig_91.png
    :align: center
    :width: 240px

    Demo figure.
.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 120px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: toml

    a = 1
b = 2

.. separator: 9

.. code-block:: json

    { "k": "v" }
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_33.png
    :align: right
    :width: 480px

    Performance case.
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 120px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 3

.. figure:: /images/fig_29.png
    :align: right
    :width: 50%

    Caption with :code:`inline`.

.. separator: 3

.. code-block:: bash

    echo hello
.. code-block:: python
print('no indent under code-block')
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python

    print('hello')
.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 240px

.. separator: 9

.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample


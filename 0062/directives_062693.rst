.. file-id: 62693
.. generated: 2025-11-06T03:45:12.927538Z

Directive Stress Suite
======================

.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.

.. separator: 8

.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.

.. separator: 1

.. code-block:: toml

    a = 1
b = 2
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 3

.. figure:: /images/fig_27.png
    :align: left
    :width: 480px

    Test only.

.. separator: 4

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python

    print('hello')

.. separator: 2

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 7

.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 1

.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_85.png
    :align: right
    :width: 480px

    Test only.

.. separator: 9

.. code-block:: python

    print('hello')

.. separator: 6

.. figure:: /images/fig_52.png
    :align: left
    :width: 120px

    Sample caption.
.. image:: /images/example_7.png
    :alt: diagram
    :align: right
    :width: 240px
.. figure:: /images/fig_75.png
    :align: center
    :width: 75%

    Sample caption.

.. separator: 4

.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. code-block:: python
print('no indent under code-block')

.. separator: 9

.. figure:: /images/fig_35.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 120px
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

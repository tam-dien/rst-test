.. file-id: 62354
.. generated: 2025-11-06T03:45:12.835760Z

Directive Stress Suite
======================

.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_6.png
    :alt: example
    :align: center
    :width: 480px

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 5

.. note::

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_46.png
    :align: left
    :width: 75%

    Performance case.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_6.png
    :alt: example
    :align: center
    :width: 120px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 5

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_9.png
    :alt: icon
    :align: left
    :width: 75%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 75%
.. figure:: /images/fig_73.png
    :align: right
    :width: 50%

    Performance case.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: yaml

    key: value

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_1.png
    :alt: diagram
    :align: left
    :width: 75%
.. code-block:: json

    { "k": "v" }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: json

    { "k": "v" }
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_30.png
    :align: center
    :width: 75%

    Sample caption.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_71.png
    :align: center
    :width: 120px

    Test only.
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample


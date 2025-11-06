.. file-id: 7126
.. generated: 2025-11-06T03:45:02.257564Z

Directive Stress Suite
======================

.. admonition:: Important

    Fusce nec tellus sed augue semper porta.

.. separator: 10

.. code-block:: toml

    a = 1
b = 2
.. code-block:: python

    print('hello')

.. separator: 9

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_87.png
    :align: left
    :width: 120px

    Performance case.

.. separator: 10

.. code-block:: toml

    a = 1
b = 2
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_3.png
    :alt: example
    :align: right
    :width: 75%
.. code-block:: json

    { "k": "v" }

.. separator: 6

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.

.. separator: 9

.. figure:: /images/fig_52.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.

.. separator: 6

.. figure:: /images/fig_73.png
    :align: left
    :width: 75%

    Caption with *emphasis*.
.. admonition:: Important

    Curabitur sodales ligula in libero.

.. separator: 10

.. image:: /images/example_9.png
    :alt: figure
    :align: left
    :width: 480px
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_72.png
    :align: center
    :width: 480px

    Performance case.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_4.png
    :alt: icon
    :align: left
    :width: 120px
.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 75%
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: yaml

    key: value
